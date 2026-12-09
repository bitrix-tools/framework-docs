---
title: Записать идентификатор в сообщение ItemIdParam::applyTo
description: Метод ItemIdParam::applyTo записывает идентификатор объекта в обертку сообщения очереди перед сохранением в брокер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemIdParam::applyTo` записывает идентификатор объекта в обертку сообщения и возвращает ту же обертку. Брокер вызывает метод при отправке, когда параметр передан в массиве `params` метода [AbstractMessage::send](../../abstract-message/send.md). В своем коде передавайте параметр в `send`, а не вызывайте `applyTo`.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\ProcessingParam\ItemIdParam`:

```php
public function applyTo(MessageBox $messageBox): MessageBox
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageBox\* | `Bitrix\Main\Messenger\Entity\MessageBox` | Задает обертку сообщения перед сохранением в брокер. Класс `MessageBox` помечен в коде как `@internal` |

## Возвращаемое значение

Метод возвращает объект `messageBox`, который получил на входе, с записанным идентификатором.

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля. При отправке брокер вызывает `applyTo` и записывает в обертку идентификатор `unit-42`:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;
use Bitrix\Main\Messenger\Entity\ProcessingParam\ItemIdParam;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
    )
    {
    }
}

(new UnitMessage('kg'))->send('units_queue', [new ItemIdParam('unit-42')]);
```

## Смотрите также

- [ItemIdParam::__construct](construct.md)
- [DelayParam::applyTo](../delay-param/apply-to.md)
