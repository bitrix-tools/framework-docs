---
title: Получить отправителя СМС Message::getSender
description: Метод Message::getSender возвращает отправителя СМС после подстановки данных в шаблон.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getSender` возвращает отправителя СМС после подстановки данных в шаблон.

Сигнатура метода в классе `Bitrix\Main\Sms\Message`:

```php
public function getSender()
```

## Возвращаемое значение

Метод возвращает номер или имя отправителя, `string`. Строка может быть пустой, например если в шаблоне указана метка `#DEFAULT_SENDER#`, а номер отправителя по умолчанию не настроен.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, собирает по нему СМС и выводит отправителя. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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

    echo $message->getSender();
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `demo`.

## Смотрите также

- [Message::getReceiver](get-receiver.md)
- [Event::createMessageList](../event/create-message-list.md)
