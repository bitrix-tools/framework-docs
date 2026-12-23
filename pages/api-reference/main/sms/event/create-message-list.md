---
title: Собрать СМС без отправки Event::createMessageList
description: Метод Event::createMessageList собирает СМС по шаблонам события и возвращает их, не отправляя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::createMessageList` собирает СМС по шаблонам события и ничего не отправляет. С ним можно проверить подстановку данных или передать текст в свой канал отправки.

Сигнатура метода в классе `Bitrix\Main\Sms\Event`:

```php
public function createMessageList(): Main\Result
```

## Возвращаемое значение

Метод возвращает объект [Result](../../result/index.md). Метод `getData` результата возвращает массив объектов [Message](../message/index.md), по одному на каждый шаблон.

При ошибке результат содержит код `Event::ERR_SITE`, если сайт не определен, или `Event::ERR_TEMPLATES`, если нет подходящего активного шаблона.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, собирает по нему СМС и выводит получателя и текст. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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

    $result = $event->createMessageList();

    foreach ($result->getData() as $message)
    {
        echo $message->getReceiver() . ': ' . $message->getText();
    }
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `+442000000000: Document 42 is ready`.

## Смотрите также

- [Event::send](send.md)
- [Message](../message/index.md)
