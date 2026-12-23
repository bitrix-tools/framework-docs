---
title: Создать СМС-событие Event::__construct
description: Конструктор Event::__construct создает СМС-событие с именем и данными, которые заменят метки в СМС-шаблоне.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Event::__construct` создает СМС-событие. По имени события класс находит СМС-шаблоны, а данными заменяет метки в них.

Сигнатура метода в классе `Bitrix\Main\Sms\Event`:

```php
public function __construct($eventName, array $fields = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| eventName\* | `string` | Имя СМС-события, на которое настроен шаблон |
| fields | `array` | Данные для подстановки. Ключ `CODE` заменяет метку `#CODE#` в тексте и в номерах отправителя и получателя. По умолчанию — пустой массив |

## Возвращаемое значение

Метод не возвращает значение. Он создает объект события. СМС отправляет метод [send](send.md).

## Особенности

- Метки `#SITE_NAME#`, `#SERVER_NAME#` и `#DEFAULT_SENDER#` класс заполняет из настроек сайта и главного модуля. Чтобы подставить свое значение, передайте его в `$fields` с тем же ключом.
- Метку, для которой нет данных, класс оставляет в тексте как есть.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, создает событие и выводит собранный текст. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\SiteTable;
use Bitrix\Main\Sms\Event;
use Bitrix\Main\Sms\TemplateTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTransaction();

try
{
    $template = TemplateTable::createObject();
    $template->setEventName('DOCUMENT_READY');
    $template->setSender('demo');
    $template->setReceiver('#USER_PHONE#');
    $template->setMessage('Document #DOCUMENT_ID# is ready');
    $template->setLanguageId('ru');
    $template->addToSites(SiteTable::getEntity()->wakeUpObject('s1'));
    $template->save();

    $event = new Event('DOCUMENT_READY', [
        'DOCUMENT_ID' => 42,
        'USER_PHONE' => '+442000000000',
    ]);
    $event->setSite('s1')->setLanguage('ru');

    $messages = $event->createMessageList()->getData();

    echo $messages[0]->getText();
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `Document 42 is ready`.

## Смотрите также

- [Event::send](send.md)
- [Event::createMessageList](create-message-list.md)
- [Отправка СМС](../../../../cms-basics/sms.md)
