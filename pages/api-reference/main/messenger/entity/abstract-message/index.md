---
title: AbstractMessage — сообщение для очереди
description: Класс Bitrix\Main\Messenger\Entity\AbstractMessage — базовый класс сообщения, которое код сайта отправляет в очередь, а обработчик очереди получает позже.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Messenger\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

{% note warning "" %}

Очереди сообщений находятся в альфа-версии. Классы очередей могут измениться в следующих обновлениях без сохранения обратной совместимости.

{% endnote %}

## Когда использовать

Класс `AbstractMessage` — базовый класс сообщения для очередей Bitrix Framework. Унаследуйте от него свой класс, объявите данные сообщения параметрами конструктора с модификатором `public` и отправьте объект в очередь методом [send](send.md). Обработчик очереди получит копию объекта позже.

Класс объявлен абстрактным, но абстрактных методов в нем нет. Метод [jsonSerialize](json-serialize.md) сохраняет все публичные свойства, а метод [createFromData](create-from-data.md) восстанавливает объект через конструктор. Свойство, которого нет среди параметров конструктора, при восстановлении теряется.

Без доработки методы работают со строками, числами, логическими значениями и массивами таких значений. Если параметр конструктора ждет объект или перечисление, переопределите `createFromData`.

Подробнее об очередях — в статье [Очереди сообщений](../../../../../framework/messenger.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [send](send.md) | Отправляет сообщение в очередь | |
| [createFromData](create-from-data.md) | Создает объект сообщения из массива сохраненных данных | |
| [jsonSerialize](json-serialize.md) | Возвращает публичные свойства сообщения массивом для JSON | |

## Наследование

Класс реализует интерфейс `Bitrix\Main\Messenger\Entity\MessageInterface`, который расширяет `\JsonSerializable`. Интерфейс требует методы `createFromData` и `jsonSerialize`. В коде интерфейс помечен как `@internal`.

## Примеры

**Пример.** Класс `UnitMessage` модуля `vendor.module` передает код единицы измерения и число знаков после запятой:

```php
<?php
namespace Vendor\Module\Public\Message;

use Bitrix\Main\Messenger\Entity\AbstractMessage;

class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
        public readonly int $precision,
    )
    {
    }
}
```

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля:

```php
<?php
use Bitrix\Main\Loader;
use Vendor\Module\Public\Message\UnitMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::requireModule('vendor.module');

(new UnitMessage('kg', 3))->send('units_queue');
```

Брокер сохранит сообщение с данными `{"code":"kg","precision":3}`.

## Смотрите также

- [DelayParam](../processing-param/delay-param/index.md)
- [ItemIdParam](../processing-param/item-id-param/index.md)
- [Очереди сообщений](../../../../../framework/messenger.md)
