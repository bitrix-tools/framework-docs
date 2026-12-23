---
title: Выбрать шаблон по идентификатору Event::setTemplate
description: Метод Event::setTemplate выбирает СМС-шаблон по идентификатору вместо поиска по имени события и языку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::setTemplate` выбирает СМС-шаблон по идентификатору. С ним класс не ищет шаблоны по имени события и языку.

Сигнатура метода в классе `Bitrix\Main\Sms\Event`:

```php
public function setTemplate($templateId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| templateId\* | `int` | Идентификатор СМС-шаблона |

## Возвращаемое значение

Метод возвращает текущий объект `Event`, поэтому вызовы можно объединить в цепочку.

## Особенности

Шаблон должен быть активным и привязанным к сайту события. Иначе [send](send.md) и [createMessageList](create-message-list.md) вернут ошибку с кодом `Event::ERR_TEMPLATES`.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, выбирает его по идентификатору, хотя имя события другое, и выводит текст. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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

    $event = new Event('ANOTHER_EVENT', ['DOCUMENT_ID' => 42]);
    $event->setSite('s1')->setTemplate($template->getId());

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

- [Event::setLanguage](set-language.md)
- [TemplateTable](../template-table/index.md)
