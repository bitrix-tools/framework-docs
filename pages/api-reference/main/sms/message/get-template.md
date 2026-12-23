---
title: Получить шаблон СМС Message::getTemplate
description: Метод Message::getTemplate возвращает СМС-шаблон, по которому собрано сообщение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getTemplate` возвращает СМС-шаблон, по которому собрано сообщение.

Сигнатура метода в классе `Bitrix\Main\Sms\Message`:

```php
public function getTemplate(): ?Template
```

## Возвращаемое значение

Метод возвращает объект шаблона `Bitrix\Main\Sms\Template`. Это объект ORM-класса [TemplateTable](../template-table/index.md), его поля читают методы вида `getId` и `getEventName`. Если сообщение собрано не по шаблону, метод возвращает `null`.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, собирает по нему СМС и выводит имя события из шаблона. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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

    echo $message->getTemplate()->getEventName();
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `DOCUMENT_READY`.

## Смотрите также

- [TemplateTable](../template-table/index.md)
- [Event::createMessageList](../event/create-message-list.md)
