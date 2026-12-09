---
title: Создать параметр с задержкой в секундах DelayParam::__construct
description: Конструктор DelayParam создает параметр отправки, который откладывает обработку сообщения очереди на заданное число секунд.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `DelayParam::__construct` создает параметр отправки с задержкой в секундах. Конструктор записывает значение в публичное свойство `delay`, доступное только для чтения.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam`:

```php
public function __construct(public readonly int $delay)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| delay\* | `int` | Задает задержку обработки в секундах. Задержка `0` и меньше обработку не откладывает, и сообщение доступно обработчику сразу после отправки |

## Особенности

Конструктор принимает любое целое число и не проверяет знак.

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля и откладывает обработку на десять минут:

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

- [DelayParam::delayFor](delay-for.md)
- [DelayParam::delayUntil](delay-until.md)
- [AbstractMessage::send](../../abstract-message/send.md)
