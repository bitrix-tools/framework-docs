---
title: Получить получателя СМС Message::getReceiver
description: Метод Message::getReceiver возвращает номер получателя СМС после подстановки данных в шаблон.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getReceiver` возвращает номер получателя СМС после подстановки данных в шаблон.

Сигнатура метода в классе `Bitrix\Main\Sms\Message`:

```php
public function getReceiver()
```

## Возвращаемое значение

Метод возвращает номер получателя, `string`.

## Особенности

Метод не проверяет и не меняет формат номера. Если данных для метки не было, в строке останется сама метка, например `#USER_PHONE#`.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, собирает по нему СМС и выводит номер получателя. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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

    $message = $event->createMessageList()->getData()[0];

    echo $message->getReceiver();
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `+442000000000`.

## Смотрите также

- [Message::getSender](get-sender.md)
- [Event::createMessageList](../event/create-message-list.md)
