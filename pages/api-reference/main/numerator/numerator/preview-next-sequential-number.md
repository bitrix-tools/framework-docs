---
title: Посмотреть следующее значение счетчика Numerator::previewNextSequentialNumber
description: Метод Numerator::previewNextSequentialNumber возвращает число, которое нумератор подставит вместо {NUMBER} при следующем вызове getNext.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::previewNextSequentialNumber` возвращает число, которое нумератор подставит вместо `{NUMBER}` при следующем вызове [getNext](get-next.md). Счетчик метод не меняет. Значение передают в параметр `whereNumber` метода [setNextSequentialNumber](set-next-sequential-number.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function previewNextSequentialNumber($hash = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash | `string\|int` | Задает хеш счетчика, как в методе [getNext](get-next.md). По умолчанию — `null` |

## Возвращаемое значение

- Число из счетчика.
- Значение параметра `start` генератора, если номер еще ни разу не выдавался.
- `null`, если в шаблоне нет `{NUMBER}` или нумератор еще не сохранен.

## Особенности

Если задан параметр `periodicBy` и наступил новый период, `getNext` выдаст значение `start`, а не число из этого метода.

## Примеры

**Пример.** Код выводит следующее значение счетчика нумератора с кодом `vendor_module_doc`. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    var_dump($numerator->previewNextSequentialNumber());
}
```

Для нового нумератора код выведет `int(1)`.

## Смотрите также

- [Numerator::setNextSequentialNumber](set-next-sequential-number.md)
- [Numerator::hasSequentialNumber](has-sequential-number.md)
- [Изменить следующий номер](../../../../advanced/numerator.md#set-next-number)
