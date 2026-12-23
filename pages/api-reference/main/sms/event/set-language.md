---
title: Задать язык шаблона Event::setLanguage
description: Метод Event::setLanguage задает язык, на котором класс ищет СМС-шаблоны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::setLanguage` задает язык, на котором класс ищет СМС-шаблоны. Подходят шаблоны с этим языком и шаблоны без языка.

Сигнатура метода в классе `Bitrix\Main\Sms\Event`:

```php
public function setLanguage($languageId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| languageId\* | `string` | Идентификатор языка, например `ru` или `en` |

## Возвращаемое значение

Метод возвращает текущий объект `Event`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Если метод не вызвать, класс берет текущий язык.
- Язык не учитывается, если шаблон выбран методом [setTemplate](set-template.md).

## Примеры

**Пример.** Код создает внутри транзакции временный СМС-шаблон, привязанный к английскому языку, и ищет его сначала для английского, затем для русского. СМС код не отправляет. В конце код откатывает транзакцию, и шаблон пропадает:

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
    $template->setLanguageId('en');
    $template->addToSites(SiteTable::getEntity()->wakeUpObject('s1'));
    $template->save();

    $event = new Event('DOCUMENT_READY', [
        'DOCUMENT_ID' => 42,
        'USER_PHONE' => '+442000000000',
    ]);
    $event->setSite('s1');

    var_dump($event->setLanguage('en')->createMessageList()->isSuccess());
    var_dump($event->setLanguage('ru')->createMessageList()->isSuccess());
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Event::setSite](set-site.md)
- [Event::setTemplate](set-template.md)
