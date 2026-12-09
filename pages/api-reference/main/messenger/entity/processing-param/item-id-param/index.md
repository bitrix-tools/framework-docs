---
title: ItemIdParam — идентификатор объекта для сообщения очереди
description: Класс Bitrix\Main\Messenger\Entity\ProcessingParam\ItemIdParam — параметр отправки, который сохраняет вместе с сообщением очереди идентификатор объекта.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Messenger\Entity\ProcessingParam`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

{% note warning "" %}

Очереди сообщений находятся в альфа-версии. Классы очередей могут измениться в следующих обновлениях без сохранения обратной совместимости.

{% endnote %}

## Когда использовать

Класс `ItemIdParam` — параметр отправки сообщения в очередь. Параметр сохраняет вместе с сообщением идентификатор объекта, к которому относится сообщение. Ядро выводит идентификатор в записях лога об ошибках обработки фрагментом `ItemId: "unit-42"`. Исключение — ошибки `UnprocessableMessageException` и `NoLoggableException`. По идентификатору в логе можно найти сообщения конкретного объекта.

Передайте объект `ItemIdParam` в массиве параметров метода [AbstractMessage::send](../../abstract-message/send.md). Идентификатор — строка или целое число длиной до 64 символов.

Подробнее о параметрах отправки — в статье [Очереди сообщений](../../../../../../framework/messenger.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает параметр с идентификатором объекта | |
| [applyTo](apply-to.md) | Записывает идентификатор в обертку сообщения перед сохранением | |

## Свойства

| Свойство | Тип | Описание |
| --- | --- | --- |
| `itemId` | `int\|string` | Хранит идентификатор объекта. Свойство только для чтения |

## Наследование

Класс реализует интерфейс `Bitrix\Main\Messenger\Entity\ProcessingParam\ProcessingParamInterface` с методом `applyTo`. Тот же интерфейс реализует параметр [DelayParam](../delay-param/index.md).

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля и помечает его идентификатором `unit-42`:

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

- [AbstractMessage::send](../../abstract-message/send.md)
- [DelayParam](../delay-param/index.md)
- [Очереди сообщений](../../../../../../framework/messenger.md)
