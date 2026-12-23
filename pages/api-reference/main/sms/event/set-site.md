---
title: Задать сайт Event::setSite
description: Метод Event::setSite задает сайт, для которого класс ищет СМС-шаблоны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::setSite` задает сайт, для которого класс ищет СМС-шаблоны. Вызывайте метод, если нужен шаблон другого сайта или текущего сайта нет, например в административном разделе.

Сигнатура метода в классе `Bitrix\Main\Sms\Event`:

```php
public function setSite($siteId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `string` | Идентификатор сайта, например `s1` |

## Возвращаемое значение

Метод возвращает текущий объект `Event`, поэтому вызовы можно объединить в цепочку.

## Особенности

Если метод не вызвать, класс берет текущий сайт. Если его нет, [send](send.md) и [createMessageList](create-message-list.md) вернут ошибку с кодом `Event::ERR_SITE`.

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, ищет его на сайте `s1` и выводит, найден ли шаблон. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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

    var_dump($event->createMessageList()->isSuccess());
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `bool(true)`.

## Смотрите также

- [Event::setLanguage](set-language.md)
- [Event::send](send.md)
