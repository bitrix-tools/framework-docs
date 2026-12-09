---
title: Записать время доступности сообщения DelayParam::applyTo
description: Метод DelayParam::applyTo записывает в обертку сообщения очереди время, с которого сообщение доступно обработчику.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DelayParam::applyTo` записывает в обертку сообщения время, с которого сообщение доступно обработчику, и возвращает ту же обертку. Брокер вызывает метод при отправке, когда параметр передан в массиве `params` метода [AbstractMessage::send](../../abstract-message/send.md). В своем коде передавайте параметр в `send`, а не вызывайте `applyTo`.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam`:

```php
public function applyTo(MessageBox $messageBox): MessageBox
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageBox\* | `Bitrix\Main\Messenger\Entity\MessageBox` | Задает обертку сообщения перед сохранением в брокер. Класс `MessageBox` помечен в коде как `@internal` |

## Возвращаемое значение

Метод возвращает объект `messageBox`, который получил на входе, с записанным временем доступности.

## Особенности

- Метод отсчитывает задержку от момента вызова. Время доступности равно времени вызова плюс значение свойства `delay` в секундах.
- Задержка `0` и меньше обработку не откладывает. Метод не меняет обертку, и сообщение доступно обработчику сразу после отправки.

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля. При отправке брокер вызывает `applyTo` и записывает время доступности на десять минут позже текущего:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;
use Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
    )
    {
    }
}

(new UnitMessage('kg'))->send('units_queue', [new DelayParam(600)]);
```

## Смотрите также

- [DelayParam::__construct](construct.md)
- [ItemIdParam::applyTo](../item-id-param/apply-to.md)
- [Очереди сообщений](../../../../../../framework/messenger.md)
