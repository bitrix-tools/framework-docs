---
title: DelayParam — задержка обработки сообщения очереди
description: Класс Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam — параметр отправки, который откладывает обработку сообщения очереди на заданное число секунд.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Messenger\Entity\ProcessingParam`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

{% note warning "" %}

Очереди сообщений находятся в альфа-версии. Классы очередей могут измениться в следующих обновлениях без сохранения обратной совместимости.

{% endnote %}

## Когда использовать

Класс `DelayParam` — параметр отправки сообщения в очередь. Параметр откладывает обработку сообщения на заданное число секунд. Брокер сохраняет сообщение сразу, но обработчик получит его только после задержки.

Передайте объект `DelayParam` в массиве параметров метода [AbstractMessage::send](../../abstract-message/send.md). Создать параметр можно тремя способами:

- конструктором [__construct](construct.md) — задержка в секундах,
- методом [delayFor](delay-for.md) — задержка на интервал `\DateInterval`,
- методом [delayUntil](delay-until.md) — задержка до заданной даты и времени.

Задержка `0` и меньше обработку не откладывает, и сообщение доступно обработчику сразу после отправки.

Подробнее о параметрах отправки — в статье [Очереди сообщений](../../../../../../framework/messenger.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает параметр с задержкой в секундах | |
| [delayFor](delay-for.md) | Создает параметр с задержкой на интервал `\DateInterval` | |
| [delayUntil](delay-until.md) | Создает параметр с задержкой до заданной даты и времени | |
| [applyTo](apply-to.md) | Записывает в обертку сообщения время, с которого сообщение доступно обработчику | |

## Свойства

| Свойство | Тип | Описание |
| --- | --- | --- |
| `delay` | `int` | Хранит задержку в секундах. Свойство только для чтения |

## Наследование

Класс реализует интерфейс `Bitrix\Main\Messenger\Entity\ProcessingParam\ProcessingParamInterface` с методом `applyTo`. Тот же интерфейс реализует параметр [ItemIdParam](../item-id-param/index.md).

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля и откладывает обработку на один час:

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

(new UnitMessage('kg'))->send('units_queue', [
    DelayParam::delayFor(new \DateInterval('PT1H')),
]);
```

## Смотрите также

- [AbstractMessage::send](../../abstract-message/send.md)
- [ItemIdParam](../item-id-param/index.md)
- [Очереди сообщений](../../../../../../framework/messenger.md)
