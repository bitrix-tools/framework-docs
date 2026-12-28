---
title: События и расширение модуля
description: "Обработка жизненного цикла документов и регистрация собственных провайдеров, тел документов, хранилищ и базовых классов модуля documentgenerator."
---

Модуль Генератор документов `documentgenerator` отправляет события при обработке, сохранении и удалении объектов. Обработчики позволяют связать документ с объектом другого модуля, продолжить сценарий после преобразования файла и очистить связанные данные.

Для добавления собственных классов используйте события реестров. Они регистрируют провайдеры данных, типы тела документа и хранилища. Для подмены провайдера и базовых классов драйвера служат отдельные события. Модуль отправляет их один раз за PHP-запрос: при создании менеджера провайдеров и драйвера.

## Выбрать точку расширения

Точки расширения делятся на два вида:

-  события жизненного цикла уведомляют об операциях с документами и шаблонами,

-  события расширения добавляют или заменяют классы модуля.

### События жизненного цикла

#|
|| **Задача** | **Событие** | **Результат обработчика** ||
|| Изменить значения перед обработкой тела | `onBeforeProcessDocument` | Возвращаемое значение не используется ||
|| Связать новый документ с объектом приложения | `onCreateDocument` | Возвращаемое значение не используется ||
|| Обновить связанную запись после повторного сохранения | `onUpdateDocument` | Возвращаемое значение не используется ||
|| Прочитать документ перед удалением или запретить удаление | `\Bitrix\DocumentGenerator\Model\Document::OnBeforeDelete` | [`Bitrix\Main\ORM\EventResult`](../../api-reference/main/orm/event-result/index.md) с ошибкой отменяет удаление ||
|| Очистить связь после удаления документа | `\Bitrix\DocumentGenerator\Model\Document::OnAfterDelete` | Возвращаемое значение не отменяет удаление ||
|| Очистить данные после окончательного удаления шаблона | `onDeleteTemplate` | Возвращаемое значение не используется ||
|| Продолжить работу после преобразования файла | `onDocumentTransformationComplete` | Возвращаемое значение не используется ||
|| Обработать дополнительные поля шаблона | `onModifyCustomFields` | Возвращаемое значение не используется ||
|| Зафиксировать открытие публичного документа | `onPublicView` | Возвращаемое значение не используется ||
|#

Модуль не отменяет уже выполненные действия, если обработчик события завершился с ошибкой. Возвращаемое значение обработчика также не отменяет создание, обновление или другое действие с документом. Удаление документа можно отменить только в ORM-событии `OnBeforeDelete`.

Необработанное исключение из обработчика прерывает вызов, который отправил событие. Например, при исключении в `onCreateDocument` метод `getFile()` не вернет `Result`, хотя документ уже сохранен. Поэтому перехватывайте исключения внутри обработчика.

Используйте события жизненного цикла для интеграции и синхронизации. Обязательные проверки выполняйте до вызова API генератора.

### События расширения

#|
|| **Задача** | **Событие** | **Результат обработчика** ||
|| Зарегистрировать корневой провайдер | `onGetDataProviderList` | Массив описаний классов ||
|| Зарегистрировать формат тела | `onGetBodyTypeList` | Массив описаний классов ||
|| Зарегистрировать хранилище | `onGetStorageTypeList` | Массив описаний классов ||
|| Подменить провайдер наследником | `onDataProviderManagerFillSubstitutionProviders` | [`EventResult`](../../api-reference/main/event-result/index.md) с картой замен ||
|| Подменить базовый класс драйвера | `onDriverCollectClasses` | `EventResult` с картой классов ||
|#

## Обработать жизненный цикл документа

Объект [`Bitrix\Main\Event`](../../api-reference/main/event/index.md) передает параметры события по имени. Проверяйте тип и состояние полученного объекта перед работой с данными другого модуля.

События документа приходят для документов всех модулей, в том числе CRM. Чтобы обработать только свои, проверьте класс провайдера, который возвращает `Document::getProvider()`. Идентификатор исходного объекта возвращает метод провайдера `getSource()`.

### Перед обработкой тела {#before-body-processing}

Событие `documentgenerator:onBeforeProcessDocument` срабатывает в начале обработки нового документа и при каждом обновлении сохраненного. Модуль уже получил актуальный номер документа, но еще не проверил шаблон и не вызвал обработку тела документа.

Параметр `document` содержит текущий объект `Bitrix\DocumentGenerator\Document`. Обработчик может добавить внешние значения через методы документа. Возвращаемое значение обработчика модуль не читает, поэтому через это событие нельзя отменить генерацию.

**Пример.** Обработчик задает значение для плейсхолдера `INTEGRATION_STATUS` перед обработкой тела. Добавьте `{INTEGRATION_STATUS}` в шаблон, иначе значение не попадет в файл.

```php
use Bitrix\DocumentGenerator\Document;
use Bitrix\Main\Event;

final class DocumentGeneratorHandlers
{
    public static function onBeforeProcessDocument(Event $event): void
    {
        $document = $event->getParameter('document');

        if (!$document instanceof Document)
        {
            return;
        }

        // Чтобы обработать только свои документы, проверьте класс $document->getProvider()
        $document->setValues([
            'INTEGRATION_STATUS' => 'Передан в обработку',
        ]);
    }
}
```

Не запускайте из обработчика `update()` или другой сценарий, который повторно обрабатывает тот же документ. Такой вызов снова отправит `onBeforeProcessDocument` и создаст рекурсию.

### После создания и обновления

События `onCreateDocument` и `onUpdateDocument` срабатывают только после успешного сохранения тела и записи документа. Оба события передают параметр `document` с объектом `Bitrix\DocumentGenerator\Document`.

#|
|| **Событие** | **Когда срабатывает** | **Что уже изменилось** ||
|| `onCreateDocument` | При первой записи документа | Документ получил идентификатор, а исходный файл сохранен ||
|| `onUpdateDocument` | При сохранении существующего документа | Запись и исходный файл заменены, идентификаторы прежних PDF и JPG сброшены ||
|#

Событие `onCreateDocument` приходит во время первого вызова `getFile()`, а `onUpdateDocument` — во время вызова `update()`. Исходный файл к этому моменту сохранен, но задача на создание PDF и JPG еще не поставлена. В обработчике доступны идентификатор `$document->ID` и исходный файл. Чтобы получить ссылку на него, вызовите `getFile(false, true)`. Не вызывайте `getFile(true)`, иначе задача преобразования может быть поставлена дважды. Для производных форматов используйте `onDocumentTransformationComplete`.

Свойства документа, например `ID` и `FILE_ID`, описаны в статье [Документы](./document-generation.md).

**Пример.** Обработчик отбирает документы, созданные по заказу, и передает идентификаторы документа и заказа в собственный сервис интеграции. При сбое он записывает в журнал исключение с идентификатором документа.

```php
use Bitrix\DocumentGenerator\Document;
use Bitrix\Main\Application;
use Bitrix\Main\Event;
use MyCompany\Orders\Document\OrderDataProvider;

final class DocumentGeneratorHandlers
{
    public static function onCreateDocument(Event $event): void
    {
        $document = $event->getParameter('document');

        if (!$document instanceof Document)
        {
            return;
        }

        // Пропускаем документы других модулей
        $provider = $document->getProvider();

        if (!$provider instanceof OrderDataProvider)
        {
            return;
        }

        $documentId = (int)$document->ID;
        $orderId = (int)$provider->getSource();

        if ($documentId <= 0 || $orderId <= 0)
        {
            return;
        }

        try
        {
            DocumentIntegrationService::enqueueOnce($documentId, $orderId);
        }
        catch (\Throwable $exception)
        {
            // Добавляем в журнал этап интеграции и идентификатор документа
            $logException = new \RuntimeException(
                'Не удалось поставить задание для документа ' . $documentId,
                0,
                $exception
            );

            Application::getInstance()
                ->getExceptionHandler()
                ->writeToLog($logException)
            ;
        }
    }
}
```

Класс `OrderDataProvider` — собственный провайдер из статьи [Провайдеры данных](./data-providers.md#create-own-provider). Метод `DocumentIntegrationService::enqueueOnce()` относится к модулю приложения. Реализуйте в нем постоянный признак уникальности по идентификатору документа. Не заменяйте этот признак статической переменной внутри обработчика. Статическая переменная защищает только от повторного вызова в одном PHP-запросе и не предотвращает дубли между запросами.

### При удалении документа {#pered-udaleniem-dokumenta}

У модуля нет отдельного события `onDeleteDocument`. Для интеграции с удалением используйте стандартные ORM-события модуля `documentgenerator`:

-  `\Bitrix\DocumentGenerator\Model\Document::OnBeforeDelete` — срабатывает до удаления. Обработчик еще может загрузить документ через `Document::loadById()` и получить его провайдер. Чтобы отменить удаление, верните `Bitrix\Main\ORM\EventResult`, в который методом `addError()` добавлен объект `Bitrix\Main\ORM\EntityError`. Пример — в статье [Операции с сущностями](../../orm/entity-operations.md#add-error),

-  `\Bitrix\DocumentGenerator\Model\Document::OnAfterDelete` — срабатывает после удаления записи. Загрузить документ уже нельзя.

Параметр `primary` обоих событий содержит массив первичного ключа удаляемой записи. Идентификатор документа находится в ключе `ID`.

Очищайте связь в `OnAfterDelete`. Если сделать это в `OnBeforeDelete`, а другой обработчик отменит удаление, документ останется без связи.

**Пример.** Обработчик `OnAfterDelete` удаляет связь документа с объектом приложения:

```php
use Bitrix\Main\Event;

final class DocumentGeneratorHandlers
{
    public static function onAfterDeleteDocument(Event $event): void
    {
        $primary = $event->getParameter('primary');
        $documentId = is_array($primary)
            ? (int)($primary['ID'] ?? 0)
            : 0;

        if ($documentId <= 0)
        {
            return;
        }

        // Метод removeLink() реализуйте в своем модуле
        DocumentIntegrationService::removeLink($documentId);
    }
}
```

Не удаляйте файлы документа в обработчике. ORM-модель очищает публичную ссылку и связанные файлы в собственном жизненном цикле. Обработчику интеграции достаточно удалить данные своего модуля.

### После удаления шаблона

Событие `documentgenerator:onDeleteTemplate` срабатывает после удаления записи шаблона. Параметр `templateId` содержит идентификатор удаленного шаблона типа `int`.

К этому моменту модуль уже удалил связи шаблона с провайдерами и пользователями. Используйте событие, чтобы очистить дополнительные поля, настройки или ссылки, которые хранит ваш модуль. Загрузить удаленный шаблон через `Template::loadById()` уже нельзя.

Если по шаблону созданы документы, модуль не удаляет запись, а помечает шаблон удаленным. Событие `onDeleteTemplate` в этом случае не приходит, а `Template::loadById()` возвращает шаблон, у которого `isDeleted()` равен `true`.

### После преобразования файла

Событие `documentgenerator:onDocumentTransformationComplete` отправляется после обратного вызова модуля Конвертер файлов `transformer`. Оно срабатывает при успешном преобразовании, при ошибке преобразования и после исключения внутри обратного вызова.

Параметры события:

-  `documentId` — идентификатор документа типа `int`,

-  `data` — массив данных результата. После штатной обработки он содержит данные `Document::getFile(false)` и ключ `pdfId` — идентификатор записи созданного PDF или `null`, если PDF не создан. При исключении массив может быть пустым. Если документ удален до завершения преобразования, массив пуст.

В обработчике заново загрузите документ и вызовите `getFile(false, true)`. Второй аргумент нужен, чтобы ошибка преобразования осталась в данных и не сделала `Result` неуспешным. Затем проверьте `isTransformationError` и наличие `pdfUrl` и `imageUrl`. Сам факт события не гарантирует наличие PDF и JPG. Готовый пример и правила ожидания приведены в статье [Файлы, форматы и преобразование](./files-and-transformation.md#handle-server-event).

### При изменении дополнительных полей шаблона

Контроллер шаблонов отправляет событие `documentgenerator:onModifyCustomFields` после добавления или изменения шаблона, если запрос содержит непустой массив дополнительных полей.

Параметры события:

-  `templateId` — идентификатор шаблона типа `int`,

-  `customFields` — массив значений, которые собрал JavaScript формы. Ключи и значения определяет модуль, добавивший поля.

Событие предназначено для модуля, который добавил собственные поля в форму шаблона. Форма выводит такие поля через наследник абстрактного класса `Bitrix\DocumentGenerator\CustomField\Manager`. Укажите его в файле `.settings.php` в корне своего модуля:

```php
return [
    // Ключ настройки пишется целиком, с точкой
    'documentgenerator.customFields' => [
        'value' => [
            'manager' => '\\MyCompany\\Orders\\Document\\TemplateFieldManager',
        ],
        'readonly' => true,
    ],
];
```

Реализуйте в наследнике три метода:

-  `initFields(): void` — заполняет защищенное свойство `$fields` описаниями полей. Ключ — идентификатор поля, значение — массив, состав которого вы определяете сами,

-  `renderField(array $field): string` — возвращает HTML поля для формы. Метод получает одно описание из `$fields`,

-  `getDocumentFields(Document $document): array` — возвращает список полей документа. Каждый элемент — массив с ключами `UID` — код плейсхолдера, `TITLE` — название, `VALUE` — значение. Например: `[['UID' => 'OrderType', 'TITLE' => 'Тип заказа', 'VALUE' => 'Опт']]`. Если полей нет, верните пустой массив.

Идентификатор шаблона доступен в свойстве `$templateId`, для нового шаблона он может быть равен `null`. Чтобы значения попали в запрос, переопределите метод `getJavaScript(): string`. Верните из него JavaScript без тега `<script>`: форма вставляет код в свой скрипт. Код задает функцию `BX.DocumentGenerator.UploadTemplate.getCustomValues`, которая сразу возвращает объект «идентификатор поля — значение». Этот объект придет в параметре `customFields` как массив:

```php
public function getJavaScript(): string
{
    return <<<'JS'
BX.ready(() => {
    BX.DocumentGenerator.UploadTemplate.getCustomValues = () => ({
        // Поле с именем OrderType вывел метод renderField()
        OrderType: document.querySelector('[name="OrderType"]').value,
    });
});
JS;
}
```

Событие приходит для шаблонов всех модулей. Загрузите шаблон по `templateId` и убедитесь, что его `MODULE_ID` совпадает с идентификатором вашего модуля. Проверяйте структуру и допустимые значения массива в обработчике. Не считайте входные данные доверенными только потому, что событие отправил контроллер `documentgenerator`.

### При открытии публичного документа

Событие `documentgenerator:onPublicView` отправляет компонент публичного просмотра после загрузки документа и проверки хеша ссылки. Оно передает параметры:

-  `document` — объект `Bitrix\DocumentGenerator\Document`,

-  `isFirstTime` — `true`, если время просмотра публичной ссылки еще не было сохранено, посетитель не является сотрудником и компонент успешно записал время первого просмотра.

Используйте событие для действий своего модуля, например для фиксации просмотра связанного объекта. Не меняйте документ и не запускайте его генерацию из обработчика публичного просмотра. Событие может прийти из внешнего запроса, поэтому обработчик должен быть быстрым и устойчивым к повторному вызову.

## Зарегистрировать обработчик {#register-handler}

Регистрируйте постоянные обработчики один раз при установке своего модуля. В аргументе `fromModuleId` передавайте `documentgenerator`, а в `toModuleId` — идентификатор собственного модуля.

Разместите методы обработчиков в одном или нескольких классах пространства имен своего модуля и настройте их автозагрузку. В примерах классы сокращены до методов конкретного сценария. Регистрацию выполняйте в установщике модуля, а снятие регистрации — при его удалении.

**Пример.** Модуль `mycompany.documents` регистрирует обработчик создания документа:

```php
use Bitrix\Main\EventManager;
use MyCompany\Documents\DocumentGeneratorHandlers;

$eventManager = EventManager::getInstance();
$eventManager->registerEventHandler(
    'documentgenerator',
    'onCreateDocument',
    'mycompany.documents',
    DocumentGeneratorHandlers::class,
    'onCreateDocument'
);
```

При удалении модуля снимите обработчик с теми же идентификаторами модулей, именем события, классом и методом:

```php
use Bitrix\Main\EventManager;
use MyCompany\Documents\DocumentGeneratorHandlers;

$eventManager = EventManager::getInstance();
$eventManager->unRegisterEventHandler(
    'documentgenerator',
    'onCreateDocument',
    'mycompany.documents',
    DocumentGeneratorHandlers::class,
    'onCreateDocument'
);
```

Для ORM-события удаления передайте полное имя события с пространством имен и метод обработчика `onAfterDeleteDocument`:

```php
use Bitrix\Main\EventManager;
use MyCompany\Documents\DocumentGeneratorHandlers;

$eventManager = EventManager::getInstance();
$eventManager->registerEventHandler(
    'documentgenerator',
    '\Bitrix\DocumentGenerator\Model\Document::OnAfterDelete',
    'mycompany.documents',
    DocumentGeneratorHandlers::class,
    'onAfterDeleteDocument'
);
```

Общие правила регистрации и форматы событий описаны в статье [События](./../../framework/events.md).

## Расширить реестры классов

Реестры собирают классы, которые возвращают обработчики. Штатные классы модуля попадают в реестр, только если реализуют интерфейс `Nameable`. Штатные тела и хранилища его не реализуют, поэтому `Body\Docx`, `Storage\Disk` и `Storage\BFile` в списках реестров отсутствуют. На их работу это не влияет.

Для реестров используется совместимый формат события: обработчик не получает объект [`Event`](../../api-reference/main/event/index.md), а возвращает обычный массив описаний.

Каждый класс должен существовать к моменту чтения реестра и выполнять требования базового класса или интерфейса. Реестр пропускает неподходящий класс без ошибки в результате.

#|
|| **Событие** | **Требование к классу** | **Назначение** ||
|| `onGetDataProviderList` | Наследует `Bitrix\DocumentGenerator\DataProvider` и реализует `Bitrix\DocumentGenerator\Nameable` | Возвращает данные исходного объекта ||
|| `onGetBodyTypeList` | Наследует `Bitrix\DocumentGenerator\Body` и реализует `Bitrix\DocumentGenerator\Nameable` | Обрабатывает содержимое формата шаблона ||
|| `onGetStorageTypeList` | Реализует `Bitrix\DocumentGenerator\Storage` и `Bitrix\DocumentGenerator\Nameable` | Читает, сохраняет, загружает и удаляет содержимое ||
|#

Интерфейс `Bitrix\DocumentGenerator\Nameable` требует один статический метод `getLangName()` без параметров. Он возвращает строку с названием типа. Пример реализации приведен в разделе «Форматы тел документов» статьи [Файлы, форматы и преобразование](./files-and-transformation.md#document-body-formats).

Ключ внешнего массива — полное имя регистрируемого класса типа `string`. Реестр приводит ключ к нижнему регистру, поэтому в результате `getList()` ищите класс по имени в нижнем регистре. Значение содержит описание класса.

*Обязательные ключи обозначены \*.*

#|
|| **Ключ** | **Описание** ||
|| NAME\*\
`string`
| Локализованное название типа ||
|| CLASS\*\
`string`
| Полное имя регистрируемого класса ||
|| MODULE\*\
`string`
| Идентификатор модуля, который предоставляет реализацию ||
|#

### Добавить провайдер данных

Обработчик `onGetDataProviderList` возвращает провайдеры, с которых документ начинает получать данные. Полная реализация класса, регистрация и проверка результата приведены в разделе «Зарегистрировать корневой провайдер» статьи [Провайдеры данных](./data-providers.md#register-root-provider).

В ключе `MODULE` передавайте реальный идентификатор модуля расширения. По нему фильтрует список метод `DataProviderManager::getList()`, и с ним же должен совпадать `MODULE_ID` шаблона.

### Добавить тип тела и хранилище {#dobavit-tip-tela-i-hranilishe} {#add-body-and-storage}

Сначала реализуйте классы формата и хранилища. Класс формата должен обрабатывать содержимое, находить плейсхолдеры, задавать расширение файла и MIME-тип. Класс хранилища должен читать, записывать, загружать, скачивать и удалять содержимое, а также возвращать время изменения и размер.

Один класс обработчиков может зарегистрировать формат тела документа и хранилище:

```php
use MyCompany\Documents\DocumentGenerator\Body\CustomXml;
use MyCompany\Documents\DocumentGenerator\Storage\PrivateStorage;

final class DocumentGeneratorRegistryHandlers
{
    public static function getBodyTypes(): array
    {
        return [
            mb_strtolower(CustomXml::class) => [
                'NAME' => CustomXml::getLangName(),
                'CLASS' => CustomXml::class,
                'MODULE' => 'mycompany.documents',
            ],
        ];
    }

    public static function getStorageTypes(): array
    {
        return [
            mb_strtolower(PrivateStorage::class) => [
                'NAME' => PrivateStorage::getLangName(),
                'CLASS' => PrivateStorage::class,
                'MODULE' => 'mycompany.documents',
            ],
        ];
    }
}
```

Зарегистрируйте метод `getBodyTypes` на событие `onGetBodyTypeList`, а метод `getStorageTypes` — на событие `onGetStorageTypeList`:

```php
use Bitrix\Main\EventManager;
use MyCompany\Documents\DocumentGeneratorRegistryHandlers;

$eventManager = EventManager::getInstance();
$eventManager->registerEventHandler(
    'documentgenerator',
    'onGetBodyTypeList',
    'mycompany.documents',
    DocumentGeneratorRegistryHandlers::class,
    'getBodyTypes'
);
$eventManager->registerEventHandler(
    'documentgenerator',
    'onGetStorageTypeList',
    'mycompany.documents',
    DocumentGeneratorRegistryHandlers::class,
    'getStorageTypes'
);
```

Регистрация хранилища только добавляет класс в реестр. Она не делает его хранилищем по умолчанию. Чтобы назначить свое хранилище, запишите полное имя класса `PrivateStorage::class` в опцию `default_storage_type` модуля `documentgenerator`. Пример записи и порядок выбора хранилища приведены в разделе «Как хранятся файлы» статьи [Файлы, форматы и преобразование](./files-and-transformation.md#file-storage).

#### Назначить тип тела шаблону {#assign-body-type}

Регистрация типа тела тоже не назначает его шаблонам. Класс тела хранится в поле шаблона `BODY_TYPE`. Форма загрузки принимает только DOCX и при каждом сохранении записывает в это поле `Body\Docx`. Поэтому шаблон другого формата создайте или измените через ORM-класс `TemplateTable`.

Метод `TemplateTable::update()` не проверяет права, поэтому сначала вызовите [`canModifyTemplate()`](./permissions.md#check-template-modification).

**Пример.** Код сохраняет новый файл шаблона и назначает его существующему шаблону вместе с классом `CustomXml`. Прежний файл шаблона модуль удалит:

```php
use Bitrix\DocumentGenerator\Model\TemplateTable;
use Bitrix\Main\Loader;
use MyCompany\Documents\DocumentGenerator\Body\CustomXml;

Loader::requireModule('documentgenerator');
Loader::requireModule('mycompany.documents');

// $templateId — идентификатор шаблона
// $content — содержимое шаблона в формате, который обрабатывает CustomXml
$saveResult = (new CustomXml($content))->save([
    'fileName' => 'template.xml',
    // Файл относится к шаблону, а не к документу
    'isTemplate' => true,
]);

if (!$saveResult->isSuccess())
{
    throw new \RuntimeException(implode('; ', $saveResult->getErrorMessages()));
}

$result = TemplateTable::update($templateId, [
    'FILE_ID' => $saveResult->getId(),
    'BODY_TYPE' => CustomXml::class,
]);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Если класс не наследует `Body`, `TemplateTable::update()` вернет ошибку. Не сохраняйте такой шаблон в форме: она вернет тип `Body\Docx`.

При создании документа `Template` подключает модуль из своего `MODULE_ID`. Если класс тела находится в другом модуле, подключите его сами до загрузки шаблона. Иначе класс не найдется, и модуль обработает файл как DOCX.

Требования к методам тела документа приведены в разделе «Форматы тел документов» статьи [Файлы, форматы и преобразование](./files-and-transformation.md#document-body-formats), а методы и ограничения хранилища — в разделе «Как хранятся файлы» [той же статьи](./files-and-transformation.md#file-storage).

## Подменить провайдер наследником {#replace-provider-with-subclass}

Событие `documentgenerator:onDataProviderManagerFillSubstitutionProviders` позволяет заменить зарегистрированный провайдер совместимым наследником. Обработчик получает объект [`Bitrix\Main\Event`](../../api-reference/main/event/index.md) без параметров и возвращает успешный [`EventResult`](../../api-reference/main/event-result/index.md). В параметрах результата ключом служит исходный класс, а значением — класс подмены.

```php
use Bitrix\Main\Event;
use Bitrix\Main\EventResult;
use MyCompany\Orders\Document\OrderDataProvider;
use MyCompany\Orders\Document\OrderDataProviderExtension;

final class DocumentGeneratorExtensionHandlers
{
    public static function substituteProviders(Event $event): EventResult
    {
        return new EventResult(
            EventResult::SUCCESS,
            [
                OrderDataProvider::class => OrderDataProviderExtension::class,
            ],
            'mycompany.orders'
        );
    }
}
```

Чтобы включить подмену, зарегистрируйте метод `substituteProviders` на событие `onDataProviderManagerFillSubstitutionProviders`. Событие заполняет карту замен при создании менеджера:

-  обработчик, который зарегистрирован через `registerEventHandler()` при установке модуля, сработает в каждом PHP-запросе без дополнительных условий,

-  обработчик, который добавлен во время запроса через `addEventHandler()`, сработает, только если добавить его до первого вызова `DataProviderManager::getInstance()` или `Driver::getInstance()`.

Класс замены `OrderDataProviderExtension` должен наследовать исходный класс `OrderDataProvider`. Менеджер сравнивает имена исходных классов без учета регистра. Несовместимый класс замены он пропускает. Подмена действует и для вложенных провайдеров.

Чтобы создать исходный класс без подмены, передайте опцию `noSubstitution` в третьем аргументе метода `DataProviderManager::getDataProvider()`. Значение должно быть строго `true`, при другом значении менеджер применит подмену. Параметры метода описаны в разделе «Создать провайдер» статьи [Провайдеры данных](./data-providers.md).

**Пример.** Менеджер создает исходный провайдер заказа, даже если для него задана подмена:

```php
use Bitrix\DocumentGenerator\DataProviderManager;
use MyCompany\Orders\Document\OrderDataProvider;

// $orderId — идентификатор заказа, модули documentgenerator и mycompany.orders подключены
$provider = DataProviderManager::getInstance()->getDataProvider(
    OrderDataProvider::class,
    $orderId,
    ['noSubstitution' => true]
);
```

Метод возвращает `null`, если класс не найден или не наследует `DataProvider`.

Регистрируйте и снимайте обработчик по правилам раздела [Зарегистрировать обработчик](#register-handler).

## Подменить классы драйвера

Событие `documentgenerator:onDriverCollectClasses` заменяет базовые классы, которые создает `Bitrix\DocumentGenerator\Driver`. Подмена действует на весь модуль, поэтому используйте ее только для изменения общего поведения документов, шаблонов, прав или провайдеров. Для одного сценария используйте обработчик события или собственный провайдер.

Обработчик возвращает успешный [`EventResult`](../../api-reference/main/event-result/index.md) с одним или несколькими поддерживаемыми ключами:

#|
|| **Ключ** | **Базовый класс** ||
|| `documentClassName` | `Bitrix\DocumentGenerator\Document` ||
|| `virtualDocumentClassName` | `Bitrix\DocumentGenerator\VirtualDocument` ||
|| `templateClassName` | `Bitrix\DocumentGenerator\Template` ||
|| `userPermissionsClassName` | `Bitrix\DocumentGenerator\UserPermissions` ||
|| `dataProviderManager` | `Bitrix\DocumentGenerator\DataProviderManager` ||
|#

Значение должно быть именем класса-наследника. Драйвер проверяет наследование и оставляет штатный класс, если ключ неизвестен, значение не является строкой или класс несовместим.

```php
use Bitrix\Main\Event;
use Bitrix\Main\EventResult;
use MyCompany\Documents\DocumentGenerator\CustomUserPermissions;

final class DocumentGeneratorExtensionHandlers
{
    public static function collectDriverClasses(Event $event): EventResult
    {
        return new EventResult(
            EventResult::SUCCESS,
            [
                'userPermissionsClassName' => CustomUserPermissions::class,
            ],
            'mycompany.documents'
        );
    }
}
```

Зарегистрируйте метод `collectDriverClasses` на событие `onDriverCollectClasses` при установке модуля. При удалении модуля снимите обработчик с теми же аргументами.

Класс `CustomUserPermissions` должен наследовать `Bitrix\DocumentGenerator\UserPermissions` и поддерживать те же методы. Событие отправляется только при первом создании `Driver` в PHP-запросе. Если добавить обработчик через `addEventHandler()` после первого обращения к `Driver`, уже созданный экземпляр не изменится.

Подмена влияет на весь модуль `documentgenerator`, а не на один документ или шаблон. Проверьте создание, загрузку, обновление и удаление документов, права и интеграции других модулей. Для локального изменения поведения предпочитайте собственный провайдер или обработчик конкретного события.

## Обработать ошибки и повторные вызовы

Обработчики событий жизненного цикла выполняются синхронно в том же PHP-процессе, который отправил событие. Модуль не добавляет ошибки обработчика в `Result` операции и не использует [`EventResult`](../../api-reference/main/event-result/index.md) для отката сохраненных данных. Исключение — ORM-событие `OnBeforeDelete`. Ошибка из его обработчика отменяет удаление и попадает в результат операции.

Соблюдайте следующие правила:

1. Проверяйте именованные параметры и типы объектов до обращения к ним.

2. Перехватывайте ожидаемые исключения внутри обработчика. Сохраняйте в журнале идентификатор документа или шаблона и этап интеграции, но не содержимое документа и публичные ссылки.

3. Передавайте длительную или нестабильную операцию в очередь своего модуля. Обработчик должен быстро зафиксировать задание и завершиться.

4. Не выполняйте одно действие повторно, если обработчик получил те же данные. Например, не создавайте второе задание для того же документа. Используйте идентификатор документа, имя события и версию интеграции как ключ повторной обработки.

5. Не вызывайте повторную генерацию того же документа из `onBeforeProcessDocument`, `onCreateDocument` или `onUpdateDocument`. Если обновление необходимо, поставьте отдельное задание и храните признак уже выполненного шага.

6. Учитывайте частично завершенное состояние. События создания и обновления приходят после сохранения исходного файла, но до готовности производных форматов. Событие преобразования может передать пустой массив данных при исключении или удалении документа.

7. Не полагайтесь на порядок обработчиков разных модулей. Каждый обработчик должен получать актуальное состояние через API и не зависеть от побочного эффекта другого обработчика.

Если обязательная операция приложения должна завершиться вместе с генерацией, выполните ее в сервисе приложения до или после вызова API `Document` и самостоятельно обработайте `Result`. Событие оставьте для независимой интеграции, которую можно безопасно повторить.

## Проверить расширение

После регистрации обработчиков проверьте законченный сценарий:

1. Установите модуль расширения и убедитесь, что регистрация выполнилась один раз.

2. Создайте документ и проверьте, что `onCreateDocument` получил объект с идентификатором.

3. Обновите документ и убедитесь, что обработчик отличает обновление от создания.

4. Если нужны PDF или JPG, дождитесь `onDocumentTransformationComplete` и проверьте данные `Document::getFile(false, true)`.

5. Удалите тестовый шаблон и [документ](./document-generation.md#delete-document). Проверьте очистку данных только в модуле расширения и отсутствие повторной генерации.

6. Подключите `documentgenerator` и модуль расширения, затем получите список зарегистрированного реестра. Для провайдера используйте `DataProviderManager::getList()` с фильтром по идентификатору своего модуля. Для тела вызовите `Bitrix\DocumentGenerator\Registry\Body::getList()`, для хранилища — `Bitrix\DocumentGenerator\Registry\Storage::getList()`, затем проверьте наличие своего класса по ключу в нижнем регистре.

7. Выполните два одинаковых вызова обработчика и убедитесь, что интеграция не создает дубли.

8. Удалите модуль расширения и проверьте, что все постоянные обработчики сняты с теми же аргументами, с которыми были зарегистрированы.

## Связанные материалы

-  [События](./../../framework/events.md) — общие правила регистрации и обработки событий Bitrix Framework.

-  [Провайдеры данных](./data-providers.md) — реализация и регистрация собственного источника данных.

-  [Документы](./document-generation.md) — жизненный цикл, в который встраиваются обработчики.

-  [Файлы, форматы и преобразование](./files-and-transformation.md) — ожидание результата асинхронного преобразования.
