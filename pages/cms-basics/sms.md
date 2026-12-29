---
title: Работа с СМС
description: 'Отправка СМС в Bitrix Framework: СМС-шаблоны и класс \Bitrix\Main\Sms\Event, модуль Служба сообщений, класс SmsManager, свой провайдер, ошибки и события.'
---

Bitrix Framework использует СМС, чтобы уведомлять пользователей. Отправляет СМС модуль Служба сообщений `messageservice`. Он соединяет систему с разными СМС-провайдерами.

Отправить СМС из кода можно двумя способами:

-  [класс `\Bitrix\Main\Sms\Event`](#sms-event) — система берет текст из СМС-шаблона, который администратор редактирует в административном разделе,

-  [класс `SmsManager`](#sms-manager) — код передает номер, текст и провайдера без шаблона.

Оба способа работают, только если [модуль Служба сообщений установлен](#messageservice) и в нем есть провайдер, готовый к отправке. Почтовые уведомления устроены похоже и описаны в статье [Работа с почтой](./mail.md). Как подписаться на события ядра, рассказано в статье [События](../framework/events.md).

## Как работает отправка СМС

1. Код приложения создает СМС-событие с данными для подстановки.

2. Система находит активный СМС-шаблон по имени события, сайту и языку.

3. Система подставляет данные в шаблон вместо меток вида `#CODE#`.

4. Система передает готовое сообщение СМС-провайдеру. Провайдера задает опция *Служба отправки СМС по умолчанию* в настройках главного модуля, блок *Отправка СМС*. Если опция не заполнена, система берет первого провайдера, готового к отправке.

5. Провайдер доставляет СМС до абонента.

Метка — фрагмент шаблона вида `#CODE#`, вместо которого система подставляет переданное значение. Например, метка `#USER_NAME#` заменится на имя пользователя, а `#ORDER_ID#` — на номер заказа.

![](./_images/sms-4.png){width=2227px height=1830px}

## События и шаблоны сообщений

Чтобы отправить СМС, нужно создать тип события и связать с ним шаблон. Тип события определяет, когда отправлять сообщение, а шаблон — какой текст использовать. В шаблоне укажите метки, которые система заменит на реальные данные.

### Создать тип события

Тип события — это идентификатор, который связывает код с шаблонами СМС.

Чтобы создать новый тип события, откройте страницу *Настройки > Настройки продукта > Почтовые и СМС события > Типы событий* и нажмите *Добавить тип*.

![](./_images/sms-5.png){width=642px height=386px}

Заполните поля формы:

-  Тип события — укажите уникальное имя, например, `ORDER_READY`.

-  Вид события — выберите СМС-событие.

-  Название — напишите понятное название для каждого языка.

-  Описание — добавьте описание события, например, доступные метки.

Тип события можно создать и из кода методом `CEventType::Add()` с параметром `'EVENT_TYPE' => 'sms'`. Без этого параметра метод создает почтовое событие. Остальные параметры метода описаны в статье [Работа с почтой](./mail.md#api).

**Пример.** Создание СМС-события `ORDER_READY` для русского языка:

```php
$eventType = new CEventType();
$eventTypeId = $eventType->Add([
    'LID' => 'ru',
    'EVENT_NAME' => 'ORDER_READY',
    'EVENT_TYPE' => 'sms',
    'NAME' => 'Заказ готов к выдаче',
    'DESCRIPTION' => "#ORDER_ID# — номер заказа\n#USER_PHONE# — телефон получателя",
]);
```

### Создать шаблон

Шаблон задает текст сообщения для системных уведомлений.

Чтобы создать шаблон, откройте страницу *Настройки > Настройки продукта > Почтовые и СМС события > Шаблоны СМС* и нажмите *Добавить*.

![](./_images/sms-3.png){width=662px height=555px}

Заполните поля формы:

-  Название события — выберите тип события, который свяжет код и шаблон.

-  Активен — отметка, что система может использовать шаблон.

-  Сайты — сайт, для которого действует шаблон.

-  Язык — конкретный язык, например, `ru` или `en`. Шаблон без языка подходит для любого языка.

-  Телефон отправителя — номер, с которого система отправит СМС.

-  Телефон получателя — номер получателя сообщения.

-  Шаблон сообщения — текст сообщения с метками.

В блоке *Доступные поля* система показывает системные метки и те, которые вы указали в типе события. Метки работают в полях *Телефон отправителя*, *Телефон получателя* и *Шаблон сообщения*.

Системные метки получают такие значения, если код не передал значение с тем же ключом:

-  `#SITE_NAME#` — название сайта шаблона, если оно пустое — значение поля *Название сайта* в настройках главного модуля,

-  `#SERVER_NAME#` — адрес сервера сайта шаблона, если он пустой — значение поля *URL сайта* в настройках главного модуля,

-  `#DEFAULT_SENDER#` — значение опции *Номер отправителя по умолчанию* в настройках главного модуля, блок *Отправка СМС*.

Если поле *Телефон отправителя* после подстановки пустое, сообщение уходит с номера отправителя по умолчанию у провайдера.

### Создать шаблон из кода

С СМС-шаблонами работает ORM-класс `\Bitrix\Main\Sms\TemplateTable`. Чтобы добавить шаблон из кода, например, при установке модуля, создайте объект, заполните поля и привяжите сайты.

**Пример.** Создание активного шаблона для события `ORDER_READY` на сайте `s1`:

```php
use Bitrix\Main\SiteTable;
use Bitrix\Main\Sms\TemplateTable;

$template = TemplateTable::createObject();
$template->setEventName('ORDER_READY');
$template->setActive(true);
$template->setSender('#DEFAULT_SENDER#');
$template->setReceiver('#USER_PHONE#');
$template->setMessage('Заказ #ORDER_ID# готов к выдаче');
$template->setLanguageId('ru');
$template->addToSites(SiteTable::getEntity()->wakeUpObject('s1'));

$result = $template->save();
if ($result->isSuccess())
{
    $templateId = $result->getId();
}
```

## Класс \\Bitrix\\Main\\Sms\\Event {#sms-event}

Класс `\Bitrix\Main\Sms\Event` ищет подходящий шаблон СМС, подставляет данные и передает сообщение модулю Служба сообщений `messageservice`.

Класс входит в главный модуль, но для отправки нужен установленный модуль `messageservice`. Вызывать `Loader::includeModule('messageservice')` перед методом `send()` не нужно, метод подключает модуль при вызове. Если модуль не установлен, `send()` не отправляет сообщения и возвращает ошибку с кодом `module`.

Для каждого найденного шаблона метод `send()` создает отдельное СМС. Если событию подходят два активных шаблона, уйдут два сообщения.

### Конструктор

Конструктор принимает имя события и массив данных для подстановки:

```php
__construct($eventName, array $fields = [])
```

-  `$eventName` — имя СМС-события, совпадает с полем `EVENT_NAME` в шаблоне.

-  `$fields` — массив данных для подстановки. Ключ массива — имя метки без символов `#`, значение — строка или число. Ключ `CODE` заменит метку `#CODE#` во всех полях шаблона.

**Пример.** Событие `ORDER_READY` с номером заказа и телефоном получателя:

```php
$event = new \Bitrix\Main\Sms\Event('ORDER_READY', [
    'ORDER_ID' => 42,
    'USER_PHONE' => '+442000000000',
]);
```

### Методы

Методы `setSite()`, `setLanguage()` и `setTemplate()` возвращают объект события, поэтому их можно вызывать цепочкой.

#### Задать сайт

Метод `setSite($siteId)` задает сайт для поиска шаблона.

-  `$siteId` — строковый идентификатор сайта, например, `s1`.

**Пример.** Поиск шаблона на сайте `s1`:

```php
$event->setSite('s1');
```

По умолчанию система использует текущий сайт. Если сайт не задан и текущий сайт не определен, методы `send()` и `createMessageList()` возвращают ошибку с кодом `site`.

#### Задать язык для выбора шаблона

Метод `setLanguage($languageId)` задает язык для выбора шаблона.

-  `$languageId` — строковый идентификатор языка.

**Пример.** Выбор шаблона на русском языке:

```php
$event->setLanguage('ru'); // может быть 'ru', 'en', 'de' и так далее
```

По умолчанию система использует текущий язык. Подходят шаблоны с указанным языком и шаблоны без языка. Если у события есть только шаблон на другом языке, метод `send()` вернет ошибку с кодом `templates`.

#### Выбрать шаблон по идентификатору

Метод `setTemplate($templateId)` выбирает конкретный шаблон по `ID`.

-  `$templateId` — числовой идентификатор шаблона.

**Пример.** Выбор шаблона с `ID` 105:

```php
$event->setTemplate(105);
```

Если указать шаблон по `ID`, система не будет искать его по событию и языку. Шаблон по-прежнему должен быть активным и привязанным к сайту события, иначе метод `send()` вернет ошибку с кодом `templates`.

#### Отправить СМС

Метод `send($directly)` отправляет СМС.

-  `$directly` — `bool`, по умолчанию `false`, то есть сообщение попадает в очередь. Если установить `true`, сообщение отправится без очереди.

**Пример.** Отправка через очередь:

```php
$result = $event->send(false);
```

Метод возвращает объект [`\Bitrix\Main\Result`](../api-reference/main/result/index.md). Код ошибки возвращает метод `getCode()` объекта ошибки. Коды доступны как константы класса `Event`.

| Код | Константа | Когда возникает |
|---|---|---|
| `module` | `Event::ERR_MODULE` | Модуль `messageservice` не установлен. Сообщения не отправляются |
| `site` | `Event::ERR_SITE` | Сайт не задан через `setSite()`, и текущий сайт не определен |
| `templates` | `Event::ERR_TEMPLATES` | Нет активного шаблона для события, сайта и языка или для `ID` из `setTemplate()` |

Ошибки модуля Служба сообщений, например, «Некорректное поле Отправитель сообщения», метод добавляет в тот же результат. Перечень таких ошибок — в разделе [Обработка ошибок](#errors).

Если обработчик [события onBeforeSendSms](#on-before-send-sms) отменил отправку, метод `send()` все равно возвращает успешный результат.

**Пример.** Вывод текстов ошибок, если отправка не удалась:

```php
if (!$result->isSuccess())
{
    foreach ($result->getErrorMessages() as $msg)
    {
        echo $msg;
    }
}
```

#### Получить список сообщений

Метод `createMessageList()` получает список сообщений на основе шаблонов и ничего не отправляет. Вызовите его, чтобы проверить подстановку меток или передать текст в свой канал отправки.

**Пример.** Получение сообщений, собранных по шаблонам события:

```php
$result = $event->createMessageList();

if ($result->isSuccess())
{
    $messages = $result->getData();
}
```

Метод возвращает объект `\Bitrix\Main\Result`. Метод `getData()` результата возвращает массив объектов `\Bitrix\Main\Sms\Message`, по одному на шаблон. У объекта сообщения есть методы:

-  `getSender()` — телефон отправителя после подстановки меток, может быть пустой строкой,

-  `getReceiver()` — телефон получателя после подстановки меток,

-  `getText()` — текст сообщения после подстановки меток,

-  `getTemplate()` — объект шаблона `\Bitrix\Main\Sms\Template`, по которому собрано сообщение.

При ошибке метод возвращает те же коды `site` и `templates`, что и `send()`.

### Примеры

Примеры показывают три варианта отправки по шаблону — через очередь, без очереди и по `ID` шаблона.

#### Отправить СМС через очередь

Сообщение отправится через систему очередей после завершения текущего запроса.

Номер получателя метод берет из поля шаблона *Телефон получателя*. Если в поле стоит метка, например `#USER_PHONE#`, передайте номер в данных события. Без него СМС не дойдет.

**Пример.** Отправка кода подтверждения по шаблону события `USER_CONFIRM_PHONE`. Это имя для примера, создайте для него свой тип события и шаблон с меткой `#USER_PHONE#` в поле получателя:

```php
use Bitrix\Main\Sms\Event;

// Создаем событие с данными для подстановки в шаблон
$event = new Event('USER_CONFIRM_PHONE', [
    'USER_PHONE' => $phoneNumber, // Номер получателя, подставится вместо #USER_PHONE#
    'CODE' => '123456',    // Подставится вместо #CODE# в шаблоне
    'USER_ID' => 42,       // Подставится вместо #USER_ID# в шаблоне
]);

// Настраиваем и отправляем сообщение
$result = $event
    ->setSite('s1')        // Указываем сайт для поиска шаблона
    ->setLanguage('ru')    // Указываем язык шаблона
    ->send(false) // false — отправка через очередь
;

// Проверяем результат отправки
if (!$result->isSuccess())
{
    foreach ($result->getErrorMessages() as $msg)
    {
        echo $msg;
    }
}
```

#### Отправить сообщение без очереди

Сообщение отправится сразу, без помещения в очередь.

**Пример.** Немедленная отправка по шаблону события `PASSWORD_RESTORE`:

```php
use Bitrix\Main\Sms\Event;

// Создаем и отправляем событие в одной строке
$result = (new Event('PASSWORD_RESTORE', $fields)) // $fields — массив данных для шаблона
    ->setSite('s1')    // Указываем сайт
    ->send(true) // true — немедленная отправка без очереди
;
```

#### Отправить сообщение по ID шаблона

Если указан `ID` шаблона, система не ищет шаблон по имени события.

**Пример.** Отправка по шаблону с `ID` 105:

```php
use Bitrix\Main\Sms\Event;

// Используем конкретный шаблон, минуя поиск по имени события
$result = (new Event('IGNORED_EVENT', $fields)) // Имя события игнорируется
    ->setSite('s1')
    ->setTemplate(105) // Используем шаблон с ID 105
    ->send() // Без аргумента — отправка через очередь
;
```

### Событие onBeforeSendSms {#on-before-send-sms}

Перед отправкой каждого сообщения метод `Event::send()` вызывает событие `onBeforeSendSms` модуля `main`. Событие срабатывает только при отправке через класс `\Bitrix\Main\Sms\Event`, методы `SmsManager` его не вызывают. Зарегистрируйте обработчик через `EventManager::addEventHandler()`, например, в файле `/local/php_interface/init.php`. Способы регистрации описаны в статье [События](../framework/events.md#register-handlers).

Параметры события:

-  `message` — объект `\Bitrix\MessageService\Message`, который будет отправлен. Методы `getTo()`, `getFrom()` и `getBody()` возвращают номер получателя, отправителя и текст. Методы `setTo()`, `setFrom()` и `setBody()` меняют их перед отправкой.

-  `template` — объект шаблона `\Bitrix\Main\Sms\Template`, по которому собрано сообщение.

Чтобы отменить отправку, верните из обработчика `new EventResult(EventResult::ERROR)`. Система пропустит это сообщение и перейдет к следующему, если шаблонов несколько. Текст ошибки в результат `send()` не попадает, метод вернет успешный результат. Если коду нужно знать об отмене, сохраните причину в обработчике сами.

К моменту события номер получателя уже [приведен к международному формату](#phone-normalization) со знаком `+`. Номер без `+` означает, что система его не распознала.

**Пример.** Обработчик отменяет отправку, если номер получателя не в международном формате:

```php
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;

// Регистрируем обработчик для проверки СМС перед отправкой
EventManager::getInstance()->addEventHandler(
    'main',
    'onBeforeSendSms',
    function (Event $event)
    {
        // Получаем объект сообщения
        $msg = $event->getParameter('message');

        // Проверяем формат номера телефона
        if (!preg_match('/^\+[1-9]\d{7,14}$/', $msg->getTo()))
        {
            // Номер не в международном формате — отменяем отправку
            return new EventResult(EventResult::ERROR);
        }

        // Если все проверки пройдены, сообщение будет отправлено
    }
);
```

## Модуль Служба сообщений {#messageservice}

Чтобы отправить СМС, система использует внешних провайдеров — сервисы, которые доставляют сообщения до абонентов. Модуль Служба сообщений `messageservice` управляет подключением к провайдерам и настройками отправки.

### Установить модуль

Чтобы установить модуль Служба сообщений, откройте страницу *Настройки > Настройки продукта > Модули* в административном разделе. В списке найдите модуль и нажмите *Установить*.

![](./_images/sms.png){width=733px height=368px}

### Настроить модуль

Настроить модуль можно на странице *Настройки > Настройки продукта > Настройки модулей > Служба сообщений*.

-  Сколько дней хранить сообщения — задает срок хранения истории СМС, по умолчанию 14 дней. Сообщения старше этого срока система удаляет.

-  Сколько сообщений отправлять за один хит — ограничивает количество СМС из очереди за один запрос, по умолчанию 5.

-  Службы отправки SMS — отображает список доступных СМС-провайдеров. Чтобы подключить сервис, нажмите на его название и заполните форму.

-  Дневные лимиты отправки SMS — ограничивает количество СМС в сутки.

![](./_images/sms-2.png "Компания Meta, владеющая WhatsApp, признана экстремистской и запрещена на территории Российской Федерации"){width=1123px height=649px}

## Класс SmsManager {#sms-manager}

Класс `\Bitrix\MessageService\Sender\SmsManager` возвращает список СМС-провайдеров и отправляет сообщения без СМС-шаблонов.

### Провайдеры

Каждый встроенный сервис отправки СМС — это класс в пространстве имен `\Bitrix\MessageService\Sender\Sms\`. Строковый идентификатор провайдера хранится в константе `ID` класса. Этот идентификатор передают в поле `SENDER_ID` при отправке.

**Пример.** Идентификаторы двух встроенных провайдеров:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\Sms\Ednaru;
use Bitrix\MessageService\Sender\Sms\SmsRu;

Loader::includeModule('messageservice'); // Без этого классы модуля не загрузятся

$smsRuId = SmsRu::ID; // 'smsru', идентификатор SMS.RU
$ednaruId = Ednaru::ID; // 'ednaru', идентификатор Edna.ru
```

{% note info "" %}

Полный список провайдеров можно получить методом `getSenders()`. В список попадают провайдеры, которые поддерживаются текущей конфигурацией, и провайдеры из обработчиков события `onGetSmsSenders`. Отправить сообщение может только провайдер, у которого метод `canUse()` возвращает `true`.

{% endnote %}

#### Методы

Подключите модуль `messageservice`, чтобы использовать методы.

**Пример.** Подключение модуля `messageservice`:

```php
\Bitrix\Main\Loader::includeModule('messageservice');
```

Методы `getSenders()`, `getDefaultSender()`, `getUsableSender()` и `getSenderById()` возвращают объекты провайдеров — наследников `\Bitrix\MessageService\Sender\Base`. У провайдера есть методы `getId()`, `getName()`, `canUse()`, `getFromList()` и `getDefaultFrom()`.

-  `getSenders()` — возвращает массив всех провайдеров из списка, в том числе ненастроенных.

**Пример.** Получение всех провайдеров:

```php
$senders = \Bitrix\MessageService\Sender\SmsManager::getSenders();
```

-  `getDefaultSender()` — возвращает провайдера по умолчанию для региона лицензии. Для `ru` это SMS.RU, для `by` — SMS-ассистент, для остальных регионов — первый провайдер из списка. Метод не проверяет, настроен ли провайдер. Если нужного провайдера нет в списке, метод возвращает `null`.

**Пример.** Получение провайдера по умолчанию:

```php
$defaultSender = \Bitrix\MessageService\Sender\SmsManager::getDefaultSender();
```

-  `getUsableSender()` — возвращает первого провайдера, у которого `canUse()` возвращает `true`. Если такого провайдера нет, возвращает `null`.

**Пример.** Получение первого провайдера, готового к отправке:

```php
$usableSender = \Bitrix\MessageService\Sender\SmsManager::getUsableSender();
```

-  `canUse()` — возвращает `true`, если есть хотя бы один провайдер, готовый к отправке.

**Пример.** Проверка, что отправить СМС можно:

```php
if (!\Bitrix\MessageService\Sender\SmsManager::canUse())
{
    // Нет настроенного провайдера, СМС не отправить
}
```

-  `getSenderById()` — возвращает провайдера по строковому идентификатору. Если провайдера с таким идентификатором нет, возвращает `null`.

**Пример.** Получение провайдера SMS.RU:

```php
$sender = \Bitrix\MessageService\Sender\SmsManager::getSenderById(
    \Bitrix\MessageService\Sender\Sms\SmsRu::ID
);
```

#### Зарегистрировать провайдера {#register-provider}

Создайте класс — наследник `\Bitrix\MessageService\Sender\Base` — и верните его объект из обработчика события `onGetSmsSenders`. Обработчик возвращает массив объектов провайдеров.

Класс должен реализовать методы:

-  `getId()` — строковый идентификатор провайдера, его передают в поле `SENDER_ID`,

-  `getName()` и `getShortName()` — название провайдера,

-  `canUse()` — `true`, если провайдер готов к отправке. При `false` отправка вернет ошибку «Служба отправки не готова к использованию»,

-  `getFromList()` — массив допустимых отправителей вида `[['id' => '...', 'name' => '...']]`. Значение поля `MESSAGE_FROM` должно совпадать с одним из `id`,

-  `sendMessage(array $messageFields)` — отправляет сообщение. Метод получает поля `SENDER_ID`, `AUTHOR_ID`, `MESSAGE_FROM`, `MESSAGE_TO`, `MESSAGE_HEADERS`, `MESSAGE_BODY` и возвращает объект `\Bitrix\MessageService\Sender\Result\SendMessage`.

Регистрируйте обработчик в файле `/local/php_interface/init.php`, а не в отдельном скрипте. Сообщение из очереди может отправиться в другом запросе, и провайдер должен быть доступен в нем. Если провайдер не найден, сообщение из очереди не отправится.

Регистрируйте обработчик до первого вызова методов `SmsManager` в запросе. Обработчик, добавленный позже, в этом запросе не сработает.

**Пример.** Тестовый провайдер, который записывает данные сообщения в журнал и возвращает фиктивный статус `DELIVERED`, не отправляя СМС. Для отправки через внешний сервис замените логику метода `sendMessage()` на вызов API провайдера.

Функция `AddMessage2Log()` пишет в файл из константы `LOG_FILENAME`. Без константы функция ничего не запишет и не сообщит об ошибке. Задайте константу в файле `init.php`, как описано в статье [Логгеры](../advanced/logger.md#logger-factory-classes).

```php
if (\Bitrix\Main\Loader::includeModule('messageservice'))
{
    class LocalSmsSender extends \Bitrix\MessageService\Sender\Base
    {
        public const ID = 'local_sms';

        public function getId()
        {
            return self::ID;
        }

        public function getName()
        {
            return 'Тестовый СМС-провайдер';
        }

        public function getShortName()
        {
            return $this->getName();
        }

        public function canUse()
        {
            return true;
        }

        public function getFromList()
        {
            return [['id' => 'test', 'name' => 'test']];
        }

        public function sendMessage(array $messageFields)
        {
            AddMessage2Log($messageFields);

            $result = new \Bitrix\MessageService\Sender\Result\SendMessage();
            $result->setStatus(\Bitrix\MessageService\MessageStatus::DELIVERED);
            $result->setExternalId(uniqid());

            return $result;
        }
    }

    \Bitrix\Main\EventManager::getInstance()->addEventHandler(
        'messageservice',
        'onGetSmsSenders',
        static function ()
        {
            return [new LocalSmsSender()];
        }
    );
}
```

### Отправка сообщений

Класс `SmsManager` создает и отправляет СМС четырьмя методами:

-  `sendMessage()` — добавляет сообщение в очередь,

-  `createMessage()` — создает объект сообщения без отправки,

-  `sendMessageDirectly()` — отправляет сообщение сразу, без очереди,

-  `createMessageListByTemplate()` — создает сообщения по СМС-шаблонам.

#### Отправить сообщение

Метод `sendMessage(array $messageFields)` добавляет сообщение в очередь отправки через указанного провайдера. Те же поля принимают методы `createMessage()` и `sendMessageDirectly()`.

*Обязательные поля обозначены \*.*

| Ключ | Описание |
|---|---|
| SENDER_ID<br>`string` | Идентификатор провайдера, например, `\Bitrix\MessageService\Sender\Sms\SmsRu::ID`. Если ключ не передан, система берет первого провайдера, готового к отправке. Если передан идентификатор, которого нет в `getSenders()`, `sendMessage()` вернет ошибку «Incorrect sender id.», а `sendMessageDirectly()` и `send()` объекта из `createMessage()` — ошибку «Не указана служба отправки сообщения» |
| AUTHOR_ID<br>`int` | `ID` пользователя, от имени которого отправлено сообщение. По умолчанию `0` |
| MESSAGE_TO*<br>`string` | Номер получателя. Система [приводит номер к международному формату](#phone-normalization) |
| MESSAGE_FROM<br>`string` | Отправитель — номер или имя. Значение должно совпадать с одним из `id` в массиве `getFromList()` провайдера. Если ключ не передан или пустой, система берет `getDefaultFrom()` провайдера — первого отправителя, `id` которого не состоит только из цифр, а если такого нет — первого из списка |
| MESSAGE_BODY*<br>`string` | Текст сообщения |
| MESSAGE_HEADERS<br>`array` | Произвольный массив дополнительных данных. Система передает массив провайдеру в метод `sendMessage()` |
| ADDITIONAL_FIELDS<br>`array` | Массив, который `sendMessage()` передает в параметр `ADDITIONAL_FIELDS` события [OnMessageSuccessfullySent](#on-message-successfully-sent). Провайдер этот массив не получает |

Метод `sendMessage()` возвращает объект `\Bitrix\Main\ORM\Data\AddResult`. При успехе метод `getId()` результата возвращает `ID` сообщения в очереди. По этому `ID` можно [проверить статус](#message-status). При ошибке метод возвращает `\Bitrix\Main\Result` или `AddResult` с текстом ошибки.

**Пример.** Отправка через очередь с отправителем по умолчанию у провайдера:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\SmsManager;
use Bitrix\MessageService\Sender\Sms\SmsRu;

Loader::includeModule('messageservice');

$sender = SmsManager::getSenderById(SmsRu::ID);
if ($sender && $sender->canUse())
{
    $result = SmsManager::sendMessage([
        'SENDER_ID' => $sender->getId(), // Идентификатор провайдера
        'AUTHOR_ID' => $authorId, // Пользователь — отправитель сообщения
        'MESSAGE_TO' => $phoneNumber, // Номер получателя
        'MESSAGE_FROM' => $sender->getDefaultFrom(), // Отправитель из getFromList() провайдера
        'MESSAGE_BODY' => 'Документ подписан', // Текст сообщения
    ]);

    if ($result->isSuccess())
    {
        $messageId = $result->getId(); // ID сообщения в очереди
    }
}
```

#### Отправить сообщение с расширенной настройкой

Метод `createMessage()` создает объект сообщения `\Bitrix\MessageService\Message` и не отправляет его.

С помощью объекта можно:

-  выбрать момент отправки — через очередь или сразу,

-  проверить данные перед отправкой методом `checkFields()` объекта сообщения.

Метод `send()` объекта сообщения возвращает `AddResult` с `ID` сообщения в очереди, метод `sendDirectly()` — объект `\Bitrix\MessageService\Sender\Result\SendMessage`.

**Пример.** Сообщение с дополнительными заголовками, отправленное через очередь:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\SmsManager;
use Bitrix\MessageService\Sender\Sms\SmsRu;

Loader::includeModule('messageservice');

$sender = SmsManager::getSenderById(SmsRu::ID);
if ($sender && $sender->canUse())
{
    $message = SmsManager::createMessage([
        'SENDER_ID' => $sender->getId(),
        'MESSAGE_TO' => $phoneNumber,
        'MESSAGE_FROM' => $sender->getDefaultFrom(),
        'MESSAGE_BODY' => 'Документ подписан',
        'MESSAGE_HEADERS' => [
            'document_id' => 15, // Свои данные передаются провайдеру
        ],
    ]);

    // Проверяем поля перед отправкой
    $check = $message->checkFields();
    if ($check->isSuccess())
    {
        // Отправить через очередь
        $result = $message->send();
    }
}
```

Чтобы отправить сообщение без очереди, замените вызов `send()` на `sendDirectly()`. Не вызывайте оба метода для одного сообщения, иначе получатель получит два СМС.

#### Отправить сообщение без очереди

Метод `sendMessageDirectly()` передает сообщение провайдеру в текущем запросе, без очереди.

Метод возвращает объект `\Bitrix\MessageService\Sender\Result\SendMessage`. Метод `getId()` результата возвращает `ID` сохраненного сообщения, метод `getStatus()` — статус от провайдера, константу класса `\Bitrix\MessageService\MessageStatus`. Если превышен дневной лимит отправки, метод вернет ошибку «Превышен дневной лимит отправки сообщений через данный сервис».

Константы `MessageStatus`:

-  `PENDING`, `DEFERRED`, `ACCEPTED`, `QUEUED`, `SENDING`, `UNKNOWN` — сообщение еще обрабатывается,

-  `SENT`, `DELIVERED`, `READ` — сообщение отправлено, доставлено или прочитано,

-  `ERROR`, `EXCEPTION`, `UNDELIVERED`, `FAILED` — сообщение не отправлено или не доставлено.

**Пример.** Немедленная отправка через SMS.RU:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\SmsManager;
use Bitrix\MessageService\Sender\Sms\SmsRu;

Loader::includeModule('messageservice');

$result = SmsManager::sendMessageDirectly([
    'SENDER_ID' => SmsRu::ID,
    'MESSAGE_TO' => '+442000000000',
    'MESSAGE_BODY' => 'Срочное сообщение',
]);

if ($result->isSuccess())
{
    $messageId = $result->getId(); // ID сохраненного сообщения
    $status = $result->getStatus(); // Константа класса MessageStatus
}
```

#### Создать сообщение по шаблону {#message-list-by-template}

Метод `createMessageListByTemplate(string $eventName, array $fields = [])` создает список сообщений на основе СМС-шаблонов. Метод ищет активные шаблоны события для текущего сайта и языка и подставляет в них данные из `$fields`. Сообщения не отправляются, пока вы не вызовете `send()` или `sendDirectly()` у каждого из них.

Сайт и язык передать методу нельзя. Если текущий сайт не определен, метод возвращает пустой массив.

Кроме данных для меток, `$fields` принимает два служебных ключа:

-  `SENDER_ID` — идентификатор провайдера. Если ключ не передан, метод берет первого провайдера, готового к отправке,

-  `DEFAULT_FROM` — отправитель для всех сообщений. Если ключ не передан, метод берет `getDefaultFrom()` провайдера. Поле *Телефон отправителя* из шаблона метод не использует.

Метод возвращает массив объектов `\Bitrix\MessageService\Message`. Если шаблоны не найдены, массив пустой, ошибка не возвращается. Если провайдер не найден и ключ `DEFAULT_FROM` не передан, вызов выбросит исключение `\Error`, поэтому перед вызовом проверьте провайдера. Без ключа `SENDER_ID` вызовите метод `SmsManager::canUse()`, с ключом — метод `getSenderById()`, как в примере ниже.

**Пример.** Создание и отправка сообщений по шаблонам события `USER_CONFIRM_PHONE`:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\SmsManager;
use Bitrix\MessageService\Sender\Sms\SmsRu;

Loader::includeModule('messageservice');

$sender = SmsManager::getSenderById(SmsRu::ID);
if ($sender && $sender->canUse())
{
    // Данные для подстановки в шаблон и служебные ключи
    $templateData = [
        'USER_PHONE' => $phoneNumber, // Номер получателя для метки #USER_PHONE#
        'CODE' => $confirmationCode, // Данные для подстановки в метку #CODE#
        'USER_ID' => $userId, // Данные для подстановки в метку #USER_ID#
        'SENDER_ID' => $sender->getId(),
        'DEFAULT_FROM' => $sender->getDefaultFrom(), // Отправитель из getFromList() провайдера
    ];

    // Создаем сообщения на основе шаблона 'USER_CONFIRM_PHONE'
    $messages = SmsManager::createMessageListByTemplate(
        'USER_CONFIRM_PHONE', // имя события, указанное в шаблоне
        $templateData
    );

    // Отправляем все созданные сообщения
    foreach ($messages as $message)
    {
        $sendResult = $message->send();
        if (!$sendResult->isSuccess())
        {
            $errors = $sendResult->getErrorMessages(); // Массив текстов ошибок
        }
    }
}
```

#### Проверить статус сообщения {#message-status}

Метод `getMessageStatus($messageId)` запрашивает статус сообщения у провайдера, который поддерживает получение статусов. Параметр `$messageId` — `ID` сообщения, который вернули `sendMessage()` или `sendMessageDirectly()`.

Статусы поддерживают провайдеры — наследники `\Bitrix\MessageService\Sender\BaseConfigurable`. Если сообщения с таким `ID` нет или провайдер наследует только `\Bitrix\MessageService\Sender\Base`, как в разделе [Зарегистрировать провайдера](#register-provider), метод выбрасывает исключение `\Error`. Оберните вызов в `try/catch (\Error)`. Если провайдер поддерживает статусы, но не смог получить статус, метод возвращает результат с ошибками.

Метод возвращает объект `\Bitrix\MessageService\Sender\Result\MessageStatus`. Значение `getStatusCode()` — число или строка, его задает провайдер. Одни провайдеры возвращают константу `\Bitrix\MessageService\MessageStatus`, другие — собственный код. Например, SMS.RU и Twilio возвращают свои коды. Прежде чем сравнивать код с константами, проверьте, что возвращает ваш провайдер.

**Пример.** Запрос статуса и обработка ошибок:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\SmsManager;

Loader::requireModule('messageservice');

try
{
    // Получаем статус сообщения по его ID
    $status = SmsManager::getMessageStatus($messageId);
}
catch (\Error $e)
{
    // Сообщение не найдено или провайдер не поддерживает статусы
    $status = null;
}

if ($status && $status->isSuccess())
{
    // Статус получен от провайдера
    $statusCode = $status->getStatusCode(); // Код статуса от провайдера
    $statusText = $status->getStatusText(); // Текстовое описание статуса
}
elseif ($status)
{
    // Провайдер вернул ошибку
    $errors = $status->getErrorMessages(); // Массив ошибок
}
```

### Нормализация номеров {#phone-normalization}

Методы `sendMessage()`, `sendMessageDirectly()` и `createMessage()` приводят номер из поля `MESSAGE_TO` к международному формату со знаком `+`. Номер получателя из шаблона при отправке через `Event::send()` система тоже приводит к этому формату. Если номер не удалось распознать, система передает его без изменений. Метод `createMessageListByTemplate()` номер не нормализует.

**Пример.** Номера до и после нормализации:

```php
// 1. Вход: 89160000000 → Выход: +79160000000
// 2. Вход: +7 (916) 000-00-00 → Выход: +79160000000
```

### Обработка ошибок {#errors}

Методы отправки возвращают объект [`Bitrix\Main\Result`](../api-reference/main/result/index.md) или его наследника. Если отправка не удалась, метод `getErrorMessages()` результата возвращает тексты ошибок из таблицы ниже.

| Текст ошибки | Причина |
|---|---|
| `Incorrect sender id.` | `sendMessage()` получил в `SENDER_ID` идентификатор, которого нет в списке провайдеров |
| Не указана служба отправки сообщения | Провайдер не найден. Неверный `SENDER_ID` в `sendMessageDirectly()` или `createMessage()`, либо нет ни одного провайдера, готового к отправке |
| Служба отправки не готова к использованию | Метод `canUse()` провайдера вернул `false`, провайдер не настроен |
| Некорректное поле Отправитель сообщения | `MESSAGE_FROM` не совпадает ни с одним `id` из `getFromList()` провайдера, или у провайдера нет отправителей |
| Не заполнено обязательное поле "MESSAGE_TO" | Не передан номер получателя. При отправке без очереди ошибка возникает после вызова провайдера, поэтому проверяйте номер до отправки |
| Не заполнено обязательное поле "MESSAGE_BODY" | Не передан текст сообщения. При отправке без очереди ошибка возникает после вызова провайдера, поэтому проверяйте текст до отправки |
| Превышен дневной лимит отправки сообщений через данный сервис | При отправке без очереди превышен дневной лимит из настроек модуля |

Методы `getMessageStatus()` и `createMessageListByTemplate()` сообщают об ошибке исключением `\Error`, а не через результат. Условия описаны в разделах [Проверить статус сообщения](#message-status) и [Создать сообщение по шаблону](#message-list-by-template).

**Пример.** Проверка результата `sendMessage()`:

```php
use Bitrix\Main\Loader;
use Bitrix\MessageService\Sender\SmsManager;

Loader::includeModule('messageservice');

$result = SmsManager::sendMessage($messageFields);
if (!$result->isSuccess())
{
    foreach ($result->getErrorMessages() as $error)
    {
        // Обработка ошибки
    }
}
```

### Событие OnMessageSuccessfullySent {#on-message-successfully-sent}

Событие `OnMessageSuccessfullySent` модуля `messageservice` возникает, когда метод `SmsManager::sendMessage()` успешно добавил сообщение в очередь. Оно не подтверждает доставку СМС. Методы `sendMessageDirectly()`, `createMessage()` и `Event::send()` событие не вызывают.

Параметры события:

-  `ID` — `ID` сообщения в очереди,

-  `ADDITIONAL_FIELDS` — массив из поля `ADDITIONAL_FIELDS`, переданного в `sendMessage()`. Если поле не передано — пустой массив.

**Пример.** Обработчик записывает в журнал `ID` сообщения, добавленного в очередь. Для записи нужна константа `LOG_FILENAME`, как в разделе [Зарегистрировать провайдера](#register-provider):

```php
use Bitrix\Main\EventManager;
use Bitrix\Main\Event;

// Логируем добавление СМС в очередь
EventManager::getInstance()->addEventHandler(
    'messageservice',
    'OnMessageSuccessfullySent',
    function (Event $event)
    {
        $messageId = $event->getParameter('ID');

        // Запишем ID сообщения, добавленного в очередь
        AddMessage2Log("СМС добавлено в очередь. ID: {$messageId}", 'messageservice');
    }
);
```
