---
title: Файлы, форматы и преобразование
description: "Получение исходного файла документа, PDF и JPG, работа со ссылками, хранилищами и ошибками преобразования в модуле documentgenerator."
---

Модуль Генератор документов `documentgenerator` сначала создает файл в формате тела шаблона, а затем при необходимости преобразует его в PDF и JPG. Класс `Bitrix\DocumentGenerator\Document` управляет файлами конкретного документа, классы `Body` обрабатывают содержимое, а реализации `Storage` сохраняют и возвращают файлы.

Используйте API документа, чтобы получить готовые ссылки и запустить преобразование. Обращайтесь к `Storage` напрямую только при разработке собственной реализации хранилища. Запись документа должна оставаться согласованной с исходным и производными файлами.

```text
тело шаблона
    -> Body обрабатывает поля
    -> Storage сохраняет исходный файл документа
    -> TransformerManager ставит задачу преобразования
    -> Storage сохраняет PDF и JPG
```

## Выбрать формат результата

Формат исходного файла зависит от класса тела шаблона. Модуль сохраняет результат обработки в том же формате, а PDF и JPG создает как дополнительные представления.

#|
|| **Результат** | **Когда создается** | **Как получить** ||
|| Исходный файл | Во время первого успешного вызова `Document::getFile()` | Ключ `downloadUrl` в данных `Result` ||
|| PDF | После успешной асинхронной задачи преобразования | Ключ `pdfUrl` в данных повторного вызова `getFile(false)` ||
|| JPG | После успешной асинхронной задачи преобразования | Ключ `imageUrl` в данных повторного вызова `getFile(false)` ||
|| Представление для печати | После создания PDF | Ключ `printUrl` в данных повторного вызова `getFile(false)` ||
|#

PDF и JPG не заменяют исходный файл. Если преобразователь недоступен, исходный документ можно сформировать и получить отдельно.

### Форматы тел документов {#document-body-formats}

Класс тела определяет:

-  как прочитать шаблон,

-  найти плейсхолдеры,

-  подставить значения и собрать содержимое документа.

Штатные классы поддерживают два исходных формата. MIME-тип — это стандартное обозначение типа содержимого файла, которое хранилище и HTTP-ответ используют вместе с расширением.

#|
|| **Класс тела** | **Расширение** | **MIME-тип** | **Производные форматы** ||
|| `Bitrix\DocumentGenerator\Body\Docx` | `docx` | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | PDF и JPG при доступном преобразователе ||
|| `Bitrix\DocumentGenerator\Body\PlainText` | `txt` | `text/plain` | PDF и JPG при доступном преобразователе ||
|#

Тип тела хранится в шаблоне. Не выбирайте класс тела по расширению уже после создания документа. Шаблон должен быть связан с классом, который умеет обработать его содержимое.

Собственный формат требует отдельного класса, который наследует `Body`. Реализуйте в нем абстрактные методы без параметров:

-  `process()` — подставляет значения в `$this->content` и возвращает `Bitrix\Main\Result`. Ошибку обработки добавьте в этот объект, тогда модуль не сохранит документ,

-  `getPlaceholders()` — возвращает массив имен плейсхолдеров без фигурных скобок,

-  `getFileExtension()` — возвращает строку с расширением без точки,

-  `getFileMimeType()` — возвращает строку с MIME-типом.

Чтобы добавить класс в реестр типов, реализуйте также интерфейс `Bitrix\DocumentGenerator\Nameable`. Его статический метод `getLangName()` возвращает строку с названием типа.

**Пример.** Класс обрабатывает текстовый XML-шаблон с плейсхолдерами вида `{Comment}`:

```php
namespace MyCompany\Documents\DocumentGenerator\Body;

use Bitrix\DocumentGenerator\Body;
use Bitrix\DocumentGenerator\Nameable;
use Bitrix\Main\Error;
use Bitrix\Main\Result;

final class CustomXml extends Body implements Nameable
{
    public static function getLangName(): string
    {
        return 'XML-документ';
    }

    public function process(): Result
    {
        $result = new Result();

        if (!is_string($this->content) || $this->content === '')
        {
            return $result->addError(new Error('Тело шаблона не содержит данных'));
        }

        $this->content = $this->replacePlaceholders();

        return $result;
    }

    public function getPlaceholders(): array
    {
        return self::matchFieldNames((string)$this->content);
    }

    public function getFileExtension(): string
    {
        return 'xml';
    }

    public function getFileMimeType(): string
    {
        return 'application/xml';
    }

    // Экранируем значение, чтобы оно не нарушило разметку XML
    protected function printValue($value, $placeholder, $modifier = '', array $params = []): string
    {
        return htmlspecialchars(
            parent::printValue($value, $placeholder, $modifier, $params),
            ENT_XML1 | ENT_QUOTES,
            'UTF-8'
        );
    }
}
```

Конструктор `Body` принимает содержимое шаблона и сохраняет его в `$this->content`. Не добавляйте в наследнике обязательные параметры конструктора, модуль передает только содержимое. Унаследованный метод `replacePlaceholders()` подставляет значения, а `matchFieldNames()` находит имена плейсхолдеров.

После обработки метод `Body::save(array $options, ?Storage $storage = null)` передает содержимое хранилищу и создает запись файла модуля. При самостоятельном вызове укажите имя файла в ключе `fileName` массива `$options`. Метод возвращает `Bitrix\Main\ORM\Data\AddResult`: `isSuccess()` показывает, сохранен ли файл, `getErrorMessages()` содержит ошибки, а `getId()` — идентификатор записи файла модуля.

Модуль создает тело документа по имени класса из поля шаблона `BODY_TYPE`. Обработчик события `documentgenerator:onGetBodyTypeList` добавляет класс в список реестра, но не назначает его шаблону. Формат описания и пример регистрации приведены в разделе «Добавить тип тела и хранилище» статьи [События и расширение модуля](./events-and-extension.md).

## Как хранятся файлы {#file-storage}

Шаблон, документ и содержимое файлов хранятся раздельно. Запись файла модуля содержит класс хранилища и внутренний идентификатор содержимого в этом хранилище.

```text
Template::FILE_ID ──> запись файла ──> Storage ──> тело шаблона

Document::FILE_ID ──> запись файла ──> Storage ──> исходный документ
Document::PDF_ID  ──> запись файла ──> Storage ──> PDF
Document::IMAGE_ID──> запись файла ──> Storage ──> JPG
```

Интерфейс `Bitrix\DocumentGenerator\Storage` отделяет работу с файлами от обработки шаблона. Реализация хранилища отвечает за сохранение, получение и удаление содержимого, но не подставляет значения полей и не запускает генерацию документа.

#|
|| **Метод `Storage`** | **Параметры** | **Результат** ||
|| `read($path)` |
-  `$path` — внутренний идентификатор содержимого в выбранном хранилище
| Строка с содержимым файла или `false` ||
|| `write($content, array $options = [])` |
-  `$content` — строка с содержимым файла
-  `$options` — параметры файла, по умолчанию пустой массив. Ключ `fileName` типа `string` содержит имя с расширением, `contentType` типа `string` — MIME-тип, `isTemplate` типа `bool` — признак тела шаблона
| `Bitrix\Main\Entity\AddResult`. Его идентификатор используют как `$path` ||
|| `upload(array $file)` |
-  `$file` — массив в формате `CFile::MakeFileArray()`. Ключ `name` содержит имя файла, `type` — MIME-тип, `size` — размер в байтах, `tmp_name` — путь к временному файлу. Модуль может добавить `fileName` с именем для сохранения, `MODULE_ID` и `isTemplate`
| `Bitrix\Main\Entity\AddResult`. Его идентификатор используют как `$path` ||
|| `download($path, $fileName = '')` |
-  `$path` — внутренний идентификатор содержимого
-  `$fileName` — имя скачиваемого файла. По умолчанию пустая строка
| `true` при успешной отправке, иначе `false` ||
|| `delete($path)` |
-  `$path` — внутренний идентификатор содержимого
| `true` при успешном удалении, иначе `false` ||
|| `getModificationTime($path)` |
-  `$path` — внутренний идентификатор содержимого
| Время изменения в виде Unix timestamp или `false` ||
|| `getSize($path)` |
-  `$path` — внутренний идентификатор содержимого
| Размер содержимого в байтах типа `int`. Штатные реализации возвращают `false`, если содержимое не найдено ||
|#

При разработке собственного хранилища выполните требования:

-  Не добавляйте обязательные параметры конструктора. Модуль создает объект только по имени класса.

-  В методах `write()` и `upload()` передайте идентификатор содержимого в `AddResult::setId()`. Модуль сохранит его в записи файла и позже передаст как `$path` в виде строки. При сбое добавьте ошибку через `addError()`.

-  Реализуйте `upload()`, если документы преобразуются в PDF и JPG. Модуль сохраняет эти файлы методом `upload()` хранилища по умолчанию.

-  Наследуйте `Bitrix\DocumentGenerator\Storage\BFile`, если исходный файл нужно преобразовывать. Модуль отправляет на преобразование файл, который зарегистрирован в `CFile`, поэтому метод `write()` должен вернуть его идентификатор. Для хранилища с другими идентификаторами доступен только исходный файл.

-  Обеспечьте автозагрузку класса до обращения к документам, например подключите свой модуль через `Loader::includeModule()`.

Чтобы добавить хранилище в реестр, реализуйте интерфейс `Nameable` и обработайте событие `documentgenerator:onGetStorageTypeList`. Пример приведен в разделе «Добавить тип тела и хранилище» статьи [События и расширение модуля](./events-and-extension.md).

Класс `Driver` предоставляет хранилище по умолчанию:

```php
use Bitrix\DocumentGenerator\Driver;
use Bitrix\Main\Loader;

if (!Loader::includeModule('documentgenerator'))
{
    throw new \RuntimeException('Модуль documentgenerator не установлен');
}

$storage = Driver::getInstance()->getDefaultStorage();
$storageClass = get_class($storage);
```

Метод `getDefaultStorage(): Storage` выбирает хранилище в следующем порядке:

1. Если в опции `default_storage_type` модуля `documentgenerator` указан класс, который реализует `Storage`, метод создает объект этого класса.

2. Если собственный класс не задан и установлен модуль `disk`, метод возвращает `Bitrix\DocumentGenerator\Storage\Disk`.

3. Если модуль `disk` не установлен, метод возвращает `Bitrix\DocumentGenerator\Storage\BFile`.

Метод всегда возвращает объект `Storage`. Базовый класс `Bitrix\DocumentGenerator\Storage\File` содержит общие файловые операции штатных хранилищ. Не назначайте его хранилищем документов. Он пишет содержимое во временные файлы, а его метод `upload()` выбрасывает `NotImplementedException`.

По умолчанию опция `default_storage_type` пуста. Чтобы назначить свое хранилище, запишите в опцию полное имя класса при установке своего модуля:

```php
use Bitrix\Main\Config\Option;
use MyCompany\Documents\DocumentGenerator\Storage\PrivateStorage;

Option::set('documentgenerator', 'default_storage_type', PrivateStorage::class);
```

Опция действует на новые файлы. Сохраненные файлы модуль читает из хранилища, указанного в их записи, поэтому не удаляйте прежний класс. Чтобы выбрать хранилище для одного документа, вызовите `$document->setStorage($storage)` до `getFile()`.

Код приложения не должен предполагать, где физически находится файл. Получайте ссылки и содержимое через API документа или выбранного `Storage`.

## Получить исходный файл

Метод `Document::getFile(bool $sendToTransformation = true, bool $skipTransformationError = false): Result` обрабатывает и сохраняет новый документ. У сохраненного документа метод возвращает данные существующего файла и при необходимости запускает создание недостающих производных форматов.

Параметры метода:

-  `$sendToTransformation` — отправлять ли недостающие PDF и JPG на преобразование. По умолчанию `true`,

-  `$skipTransformationError` — исключать ли ошибку преобразования из общего результата. По умолчанию `false`, то есть ошибка преобразования делает `Result` неуспешным. При любом значении данные `getData()` содержат `id` и `isTransformationError`, если документ сохранен.

Перед примерами подключите модуль `documentgenerator` через `Loader::includeModule()`. Переменная `$documentId` в них содержит идентификатор сохраненного документа.

Чтобы сформировать только исходный файл, передайте `false` первым аргументом:

```php
// Перед запуском подготовьте объект $document и проверьте доступ к его данным
$result = $document->getFile(false);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$data = $result->getData();
$documentId = (int)($data['id'] ?? 0);
$downloadUrl = $data['downloadUrl'];

if ($documentId <= 0)
{
    throw new \RuntimeException('Исходный файл документа не сформирован');
}
```

Перед вызовом подготовьте документ по инструкции из статьи [Документы](./document-generation.md): загрузите шаблон, создайте объект `Document`, задайте пользователя, проверьте доступ и обязательные поля.

Проверяйте `Result::isSuccess()` до чтения данных. Исключение — ошибка преобразования: при ней доступны `id` и признаки ошибки. Наличие объекта `Document` не означает, что тело обработано и файл сохранен.

### Получить файл сохраненного документа

Загрузите документ по идентификатору и вызовите `getFile(false, true)`. Первый аргумент запрещает ставить новую задачу преобразования. Второй нужен, чтобы получить исходный файл, даже если прошлое преобразование в PDF и JPG завершилось ошибкой: модуль хранит эту ошибку и без второго аргумента вернет неуспешный `Result`.

```php
use Bitrix\DocumentGenerator\Document;

$document = Document::loadById($documentId);

if ($document === null)
{
    throw new \RuntimeException('Документ не найден');
}

$result = $document->getFile(false, true);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$downloadUrl = $result->getData()['downloadUrl'];
```

При успешном `getFile()` ключ `downloadUrl` присутствует всегда. Ссылка ведет на маршрут скачивания документа, но ее наличие не подтверждает, что хранилище сможет прочитать содержимое в следующем HTTP-запросе. Проверяйте сам ответ скачивания при диагностике хранилища.

Ссылка учитывает реализацию хранилища. Не собирайте путь к файлу из `FILE_ID` и не обращайтесь напрямую к таблице файлов модуля.

## Создать PDF и JPG

Преобразование выполняет модуль Конвертер файлов `transformer`. Перед вызовом подключите модули `documentgenerator` и `transformer`:

```php
use Bitrix\Main\Loader;

if (!Loader::includeModule('documentgenerator'))
{
    throw new \RuntimeException('Модуль documentgenerator не установлен');
}

if (!Loader::includeModule('transformer'))
{
    throw new \RuntimeException('Модуль transformer не установлен');
}

$result = $document->getFile(true);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$data = $result->getData();
$pullTag = $data['pullTag'] ?? null;
```

Метод `getFile(true)` сохраняет исходный файл и ставит задачу преобразования в асинхронную очередь `documentgenerator_create`. Если PDF или JPG уже связан с документом, готовый формат исключается из задания. Если оба файла существуют, новая задача не создается.

Преобразование выполняется асинхронно, поэтому первый результат может содержать `downloadUrl` и `pullTag`, но еще не содержать `pdfUrl` и `imageUrl`. Ссылки появятся после того, как преобразователь создаст файлы и отправит результат обратно.

### Дождаться результата преобразования {#wait-for-conversion}

Узнать о завершении преобразования можно одним из трех способов: обработать серверное событие, получить уведомление Push and Pull или периодически проверять состояние документа. Выберите способ в зависимости от того, где приложение продолжает работу.

#### Обработать серверное событие {#handle-server-event}

Используйте событие `documentgenerator:onDocumentTransformationComplete`, если дальнейшие действия выполняются на сервере. Событие вызывается после обратного вызова преобразователя и передает идентификатор документа `documentId` и массив результата `data`. Событие приходит и при ошибке преобразования. В обработчике загрузите документ заново, проверьте `isTransformationError` и появление `pdfUrl` и `imageUrl`, затем продолжите сценарий приложения.

Зарегистрируйте обработчик `onDocumentTransformationComplete` при установке своего модуля. В примере модуль `mycompany.orders` получает идентификатор документа, повторно читает его состояние и продолжает работу только после появления PDF и JPG.

```php
use Bitrix\DocumentGenerator\Document;
use Bitrix\Main\Event;

final class DocumentTransformationHandlers
{
    public static function onComplete(Event $event): void
    {
        $documentId = (int)$event->getParameter('documentId');
        $eventData = $event->getParameter('data');

        if ($documentId <= 0 || !is_array($eventData))
        {
            return;
        }

        $document = Document::loadById($documentId);

        if ($document === null)
        {
            return;
        }

        // Ошибка преобразования останется в данных и не сделает Result неуспешным
        $result = $document->getFile(false, true);

        if (!$result->isSuccess())
        {
            // Запишите ошибки $result->getErrorMessages() в журнал приложения
            return;
        }

        $fileData = $result->getData();

        if (!empty($fileData['isTransformationError']))
        {
            // Обработайте transformationErrorMessage и transformationErrorCode
            return;
        }

        if (empty($fileData['pdfUrl']) || empty($fileData['imageUrl']))
        {
            return;
        }

        // Продолжите сценарий приложения с готовыми PDF и JPG
    }
}
```

Зарегистрируйте класс обработчика:

```php
use Bitrix\Main\EventManager;

EventManager::getInstance()->registerEventHandler(
    'documentgenerator',
    'onDocumentTransformationComplete',
    'mycompany.orders',
    DocumentTransformationHandlers::class,
    'onComplete'
);
```

При удалении модуля снимите обработчик с теми же идентификаторами модулей, именем события, классом и методом.

#### Получить уведомление Push and Pull

Используйте Push and Pull, если результат нужен клиентскому коду. Для этого должны быть установлены модули `transformer` и `pull`, а страница должна получать команды. Подготовка страницы описана в статье [Обновление страницы по команде сервера](../pull/quick-start.md#prepare-environment).

Метод `getFile()` возвращает тег в ключе `pullTag` и подписывает на него текущего авторизованного пользователя, если сервер очередей настроен. Вызывать `CPullWatch::Add()` отдельно не нужно. В агенте и другом коде без авторизованного пользователя подписка не создается.

Уведомление модуля `documentgenerator` приходит с командой `showImage`, а массив `params` содержит данные `getFile(false)`. Сопоставьте уведомление с документом по тегу, затем проверьте `pdfUrl`, `imageUrl` и признаки ошибки в `params`.

В PHP-шаблоне страницы подключите расширение `pull.client`, передайте тег в JavaScript и зарегистрируйте обработчик. В примере `$pullTag` содержит значение из результата `getFile(true)`, который вызван для текущего пользователя:

```php
<?php

use Bitrix\Main\UI\Extension;
use Bitrix\Main\Web\Json;

Extension::load('pull.client');
?>
<script>
BX.ready(function () {
    const pullTag = <?= Json::encode($pullTag) ?>;

    if (!pullTag)
    {
        return;
    }

    BX.PULL.subscribe({
        moduleId: 'documentgenerator',
        command: 'showImage',
        callback: function (params) {
            // Пропускаем уведомления других документов
            if (params.pullTag !== pullTag)
            {
                return;
            }

            if (params.isTransformationError)
            {
                // Обработайте ошибку преобразования
                return;
            }

            if (params.pdfUrl && params.imageUrl)
            {
                // Продолжите сценарий приложения с готовыми PDF и JPG
            }
        }
    });

    // Продлеваем подписку, пока страница открыта
    BX.PULL.extendWatch(pullTag, true);
});
</script>
```

Параметры `subscribe()` описаны в статье [JavaScript-клиент](../pull/javascript-client.md#subscribe-and-route), а продление — в статье [Подписки по тегам](../pull/watch-subscriptions.md#renew-and-stop).

Наличие `pullTag` в результате `getFile()` не подтверждает, что метод поставил новую задачу. Оба производных файла могли быть созданы раньше. Уведомление также может прийти до регистрации обработчика. Поэтому после загрузки страницы один раз проверьте готовность способом из следующего раздела.

#### Проверять готовность периодически

Если уведомления не используются или не поступили до заданного тайм-аута, снова загрузите документ и запросите данные без повторной отправки на преобразование. В примере функция возвращает ссылки на готовые файлы или `null`, пока преобразование не завершено, а при ошибке выбрасывает исключение:

```php
use Bitrix\DocumentGenerator\Document;

function getConvertedFiles(int $documentId): ?array
{
    $document = Document::loadById($documentId);

    if ($document === null)
    {
        throw new \RuntimeException('Документ не найден');
    }

    // Ошибка преобразования останется в данных и не сделает Result неуспешным
    $result = $document->getFile(false, true);

    if (!$result->isSuccess())
    {
        throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
    }

    $data = $result->getData();

    // При ошибке прекращаем опрос
    if (!empty($data['isTransformationError']))
    {
        throw new \RuntimeException(
            'Ошибка преобразования: ' . ($data['transformationErrorMessage'] ?? '')
        );
    }

    // Файлы еще не готовы, повторите проверку позже
    if (empty($data['pdfUrl']) || empty($data['imageUrl']))
    {
        return null;
    }

    return [
        'pdfUrl' => (string)$data['pdfUrl'],
        'imageUrl' => (string)$data['imageUrl'],
        'printUrl' => (string)$data['printUrl'],
    ];
}
```

При результате `null` повторяйте вызов с паузой, а по истечении тайм-аута остановите проверку. Если функцию вызывает запрос пользователя, до вызова проверьте доступ по разделу «Просмотр документа» статьи [Права доступа](./permissions.md).

Не используйте отсутствие ссылок в первом результате как признак ошибки. Сначала проверьте `isTransformationError`, затем дождитесь завершения асинхронной задачи.

### Повторно запустить преобразование {#retry-conversion}

Чтобы повторно запустить преобразование, загрузите сохраненный документ по идентификатору и вызовите `getFile(true)`. Метод поставит в очередь только отсутствующие форматы:

```php
use Bitrix\DocumentGenerator\Document;

$document = Document::loadById($documentId);

if ($document === null)
{
    throw new \RuntimeException('Документ не найден');
}

$result = $document->getFile(true);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Не вызывайте `update()` или `actualize()` только ради повторного преобразования. Эти методы заново обрабатывают тело и заменяют исходный файл.

При одновременных запросах приложение должно само предотвращать постановку дублирующих задач. Храните признак ожидаемого преобразования по идентификатору документа:

1. До вызова `getFile(true)` получите блокировку с именем документа методом [`Connection::lock()`](../../api-reference/main/db/connection/lock.md) и проверьте признак. Если он установлен, снимите блокировку и не вызывайте `getFile(true)`.

2. Если признака нет, установите его со сроком действия и снимите блокировку. Затем вызовите `getFile(true)`.

3. Снимите признак сразу, если метод вернул ошибку преобразования или в данных уже есть `pdfUrl` и `imageUrl`. В этих случаях новой задачи нет.

4. В остальных случаях снимите признак в обработчике события `documentgenerator:onDocumentTransformationComplete`.

Срок действия нужен на случай, если событие не придет. Когда он истечет, преобразование можно будет запустить снова.

## Работать со ссылками

Данные результата содержат `downloadUrl` после успешного сохранения документа и ссылки на производные файлы, идентификаторы которых уже записаны в документе.

#|
|| **Ключ** | **Назначение** | **Условие появления** ||
|| `downloadUrl` | Скачать исходный файл документа | Исходный файл сохранен ||
|| `pdfUrl` | Получить PDF | Преобразование в PDF завершено ||
|| `imageUrl` | Получить JPG | Преобразование в JPG завершено ||
|| `printUrl` | Открыть PDF в сценарии печати | PDF создан ||
|| `publicUrl` | Открыть опубликованный документ | Ключ есть всегда. Если публичная ссылка не включена, значение равно `null` ||
|#

Файловая часть результата также может содержать:

-  `publicUrlView` — массив с ключом `time`, в котором хранится время просмотра публичной ссылки — объект `Bitrix\Main\Type\DateTime` или `null`, если ссылку не открывали. Ключ появляется, если ссылка включена,

-  `transformationCancelReason` — объект `Bitrix\Main\Error` с причиной отмены задачи, если преобразователь вернул ее без ошибки,

-  `emailDiskFile` — идентификатор файла модуля Диск типа `int` для отправки по электронной почте. Это PDF или исходный файл, если PDF нет. Значение `0` означает, что файл хранится не на Диске.

{% note tip "" %}

Полная таблица данных `Result` — в статье [Документы](./document-generation.md#check-result).

{% endnote %}

Результат возвращает ссылки как объекты [`Bitrix\Main\Web\Uri`](../../api-reference/main/web/uri/index.md). Если ссылку нужно передать в строковый ответ, приведите объект к строке на границе приложения.

Не сохраняйте полученный URL как постоянный адрес файла. Реализация хранилища и параметры доступа могут измениться. Для нового запроса повторно загрузите документ и получите актуальные данные.

## Опубликовать документ по ссылке {#publish-document-link}

Публичная ссылка позволяет открыть документ без авторизации в продукте. Включайте ее только для документов, которые разрешено передавать внешнему получателю.

Для управления публичной ссылкой используйте два метода:

-  `enablePublicUrl(bool $status = true): Result` — включает ссылку или отключает ее, если передано `false`,

-  `getPublicUrl(bool $absolute = true): ?Uri` — возвращает ссылку или `null`, если она не включена. По умолчанию формирует абсолютный URL.

Перед включением публичного доступа:

1. Проверьте право пользователя на исходный объект и операцию публикации.

2. Убедитесь, что документ сформирован и содержит актуальные данные.

3. Сохраните связь между исходным объектом и документом, чтобы позднее отключить доступ.

Методы публичной ссылки не проверяют права пользователя. Проверьте право изменять документ методом `UserPermissions::canModifyDocument()` и доступ к исходному объекту методом `Document::hasAccess()`. Действие контроллера `documentgenerator.document.enablePublicUrl` тоже требует право изменять документ. Подробнее о проверках — в статье [Права доступа](./permissions.md).

Проверьте сессию и права, включите ссылку, проверьте `Result` и получите URL:

```php
use Bitrix\DocumentGenerator\Document;
use Bitrix\DocumentGenerator\Driver;
use Bitrix\Main\Engine\CurrentUser;

// Проверка сессии нужна, если код обрабатывает запрос из браузера
if (!check_bitrix_sessid())
{
    throw new \RuntimeException('Сессия истекла');
}

$userId = (int)CurrentUser::get()->getId();

if ($userId <= 0)
{
    throw new \RuntimeException('Пользователь не авторизован');
}

$document = Document::loadById($documentId);

if ($document === null)
{
    throw new \RuntimeException('Документ не найден');
}

$permissions = Driver::getInstance()->getUserPermissions($userId);

if (!$permissions->canModifyDocument($document) || !$document->hasAccess($userId))
{
    throw new \RuntimeException('Нет права публиковать документ');
}

$result = $document->enablePublicUrl();

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

$publicUrl = $document->getPublicUrl();

if ($publicUrl === null)
{
    throw new \RuntimeException('Публичная ссылка не создана');
}
```

Если исходным объектом управляет другой модуль с собственным правом на публикацию, дополнительно проверьте это право.

После завершения внешнего сценария отключите ссылку и убедитесь, что она больше не связана с документом. Перед отключением выполните те же проверки сессии и прав:

```php
// $document, $permissions и $userId получены в предыдущем примере, сессия проверена
if (!$permissions->canModifyDocument($document) || !$document->hasAccess($userId))
{
    throw new \RuntimeException('Нет права отключать ссылку');
}

$result = $document->enablePublicUrl(false);

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}

if ($document->getPublicUrl() !== null)
{
    throw new \RuntimeException('Публичная ссылка не отключена');
}
```

Не считайте удаление локально сохраненного URL отключением доступа. Нужно изменить состояние самого документа.

{% note warning "" %}

Публичная ссылка позволяет открыть документ без авторизации пользователя. Не размещайте ее в журналах, сообщениях об ошибках и открытых данных приложения.

{% endnote %}

## Заменить или удалить файлы

Файлы принадлежат сохраненному объекту `Document`, поэтому заменяйте и удаляйте их только в рамках жизненного цикла документа:

-  чтобы заменить исходный файл, используйте `update()` или `actualize()` по инструкции из раздела «Обновить сохраненный документ» статьи [Документы](./document-generation.md#update-saved-document),

-  чтобы удалить все файлы вместе с документом, используйте операцию продукта или модуля, который его создал. Подробнее — в разделе «Удалить документ» статьи [Документы](./document-generation.md#delete-document).

Не удаляйте `FILE_ID`, `PDF_ID` или `IMAGE_ID` напрямую через хранилище. Иначе запись документа продолжит ссылаться на отсутствующее содержимое.

## Обработать ошибки {#handle-errors}

Формирование исходного файла и преобразование — разные этапы. Определяйте этап сбоя до повторного запуска.

#|
|| **Признак** | **Возможная причина** | **Действие** ||
|| `getFile()` нового документа вернул неуспешный `Result`, в `getData()` нет ключа `id` | Ошибка тела шаблона, данных или записи исходного файла | Исправьте входные данные или хранилище и повторите создание документа ||
|| В `getData()` есть `id`, а `isTransformationError` равен `true`. При `$skipTransformationError = false` метод `isSuccess()` возвращает `false`, при `true` ошибка преобразования на него не влияет | Модуль `transformer` недоступен или задача завершилась ошибкой | Сохраните идентификатор документа, устраните причину и повторно вызовите `getFile(true)` ||
|| `pdfUrl` и `imageUrl` отсутствуют, `isTransformationError` равен `false` | Асинхронная задача еще не завершена или преобразование не запускали | Дождитесь события, уведомления `pull` или выполните повторную проверку позже. Если документ создан вызовом `getFile(false)`, вызовите `getFile(true)` ||
|| Маршрут `downloadUrl` не отдает файл | Запись файла или содержимое недоступны в выбранном хранилище | Проверьте связь документа с записью файла и возможность `Storage::read()` получить содержимое ||
|| Один производный формат отсутствует | Задача создала не все ожидаемые результаты | Проверьте данные ошибки и повторите преобразование после устранения причины ||
|#

Данные результата могут содержать:

-  `isTransformationError` — признак ошибки преобразования,

-  `transformationErrorMessage` — сообщение преобразователя,

-  `transformationErrorCode` — код ошибки преобразователя.

Второй аргумент `getFile()` управляет тем, должна ли ошибка преобразования сделать общий результат неуспешным. Передавайте `true` в `$skipTransformationError`, только если приложение умеет отдельно зафиксировать и обработать ошибку производных форматов.

После неуспешного `Result` загрузите документ заново через `Document::loadById()`. Повторный вызов `getFile()` у того же объекта вернет прежнюю ошибку.

**Пример.** Ошибка преобразования обрабатывается отдельно от ошибки формирования исходного файла:

```php
$result = $document->getFile(true, true);
$data = $result->getData();

if (!empty($data['isTransformationError']))
{
    $message = (string)($data['transformationErrorMessage'] ?? '');
    $code = $data['transformationErrorCode'] ?? null;

    // Передайте ошибку в журнал приложения без публичных ссылок на документ
}

if (!$result->isSuccess())
{
    throw new \RuntimeException(implode('; ', $result->getErrorMessages()));
}
```

Флаг не исправляет ошибку и не создает производные файлы. Он позволяет приложению продолжить работу с успешно сохраненным исходным документом и обработать сбой преобразования отдельно.

## Проверить результат

После файловой операции проверьте:

1. Результат операции `Result::isSuccess()` соответствует выбранной политике обработки ошибок.

2. Идентификатор документа больше нуля.

3. Исходный файл `downloadUrl` доступен для скачивания.

4. После завершения преобразования появились нужные `pdfUrl`, `imageUrl` и `printUrl`.

5. Признак ошибки преобразования `isTransformationError` равен `false` или обработан отдельно.

6. Ссылки относятся к новой версии исходного файла.

7. После отключения прежняя публичная ссылка больше не открывает документ.

Для диагностики сохраняйте идентификатор документа, этап операции и сообщения `Result`. Не записывайте в журнал содержимое документа и публичные ссылки.

## Связанные материалы

-  [Документы](./document-generation.md) — создание и обновление исходного файла документа.

-  [События и расширение модуля](./events-and-extension.md) — контракт события завершения преобразования, регистрация типов тел и хранилищ.

-  [Права доступа](./permissions.md) — проверки перед просмотром, изменением и публикацией документа.

-  [Встраивание документов в интерфейс](./components.md) — безопасный показ готовых файлов пользователю.

-  [Производительность и частые ошибки](./performance.md) — оценка задержек преобразования и повторных заданий.
