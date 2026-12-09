---
title: Создать параметр с задержкой до даты DelayParam::delayUntil
description: Статический метод DelayParam::delayUntil создает параметр отправки, который откладывает обработку сообщения очереди до заданной даты и времени.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DelayParam::delayUntil` создает параметр отправки с задержкой до заданной даты и времени. Метод считает число секунд от текущего момента до переданной даты и передает его в конструктор [__construct](construct.md).

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam`:

```php
public static function delayUntil(Date $dateTime): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dateTime\* | `Bitrix\Main\Type\Date` | Задает момент, до которого откладывать обработку. Метод принимает и объект `Bitrix\Main\Type\DateTime` |

## Возвращаемое значение

Метод возвращает объект `DelayParam`. Свойство `delay` содержит число секунд от момента вызова до переданной даты.

## Особенности

- Для даты в прошлом метод возвращает отрицательную задержку. Задержка `0` и меньше обработку не откладывает, и сообщение доступно обработчику сразу после отправки.
- Метод считает секунды в момент вызова, а время доступности отсчитывается от момента отправки. Если между вызовом и отправкой прошло время, сообщение станет доступно обработчику на столько же позже заданной даты.

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля и откладывает обработку до начала следующего дня:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;
use Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam;
use Bitrix\Main\Type\Date;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
    )
    {
    }
}

$tomorrow = (new Date())->add('1D');

(new UnitMessage('kg'))->send('units_queue', [DelayParam::delayUntil($tomorrow)]);
```

## Смотрите также

- [DelayParam::__construct](construct.md)
- [DelayParam::delayFor](delay-for.md)
- [AbstractMessage::send](../../abstract-message/send.md)
