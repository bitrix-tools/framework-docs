---
title: Загрузить нумератор по идентификатору Numerator::load
description: Статический метод Numerator::load загружает нумератор по идентификатору и передает генераторам контекст или хеш счетчика, если они заданы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::load` загружает нумератор по идентификатору. Вторым параметром метод принимает данные объекта, для которого выдают номер, или объект `Hashable` для выбора счетчика.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function load($numeratorId, $source = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int` | Задает идентификатор нумератора |
| source | `mixed` | Задает контекст для генераторов, которым нужны данные объекта, например массив `['ORDER_ID' => 15]`. Если это объект [Hashable](../hashable/index.md), метод выбирает по нему счетчик. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает объект нумератора или `null`, если:

- нумератора с таким идентификатором нет,
- сохраненные настройки не прошли проверку генераторов.

## Особенности

- Метод передает `source` и в [setDynamicConfig](set-dynamic-config.md), и в [setHash](set-hash.md). Хеш метод берет, только если `source` — объект `Hashable`. Если нужны и контекст-массив, и хеш, передайте хеш параметром метода [getNext](get-next.md).
- После загрузки метод [getId](get-id.md) возвращает идентификатор строкой.

## Примеры

**Пример.** Код находит идентификатор нумератора по коду, загружает нумератор и выдает номер. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Model\NumeratorTable;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numeratorId = NumeratorTable::getIdByCode('vendor_module_doc');
$numerator = $numeratorId ? Numerator::load($numeratorId) : null;

if ($numerator !== null)
{
    echo $numerator->getNext();
}
```

Для нового нумератора код выведет `DOC-00001`.

## Смотрите также

- [Numerator::loadByCode](load-by-code.md)
- [Numerator::getNext](get-next.md)
- [Hashable](../hashable/index.md)
- [Передать контекст](../../../../advanced/numerator.md#context)
