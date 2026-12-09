---
title: Задать следующее значение счетчика Numerator::setNextSequentialNumber
description: Метод Numerator::setNextSequentialNumber задает число, которое нумератор подставит вместо {NUMBER} в следующем номере.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::setNextSequentialNumber` задает следующее значение счетчика — число, которое нумератор подставит вместо `{NUMBER}` при следующем вызове [getNext](get-next.md). Метод нужен, например, чтобы продолжить нумерацию из другой системы.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function setNextSequentialNumber($nextNumber, $whereNumber = null, $hash = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| nextNumber\* | `int` | Задает число для следующего номера |
| whereNumber | `int` | Задает ожидаемое текущее значение счетчика из [previewNextSequentialNumber](preview-next-sequential-number.md). Счетчик изменится, только если его значение совпадает с переданным. Так изменение не перезапишет номер, который успел выдать другой запрос. При `null` или `0` счетчик меняется без сравнения. По умолчанию — `null` |
| hash | `string\|int` | Задает хеш счетчика, как в методе [getNext](get-next.md). По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result`. Результат содержит ошибку, если:

- в шаблоне нет `{NUMBER}`,
- нумератор еще ни разу не выдавал номер для этого счетчика,
- значение счетчика не совпало с `whereNumber`,
- в MySQL новое значение совпадает с текущим.

## Особенности

Объект нумератора выбирает счетчик один раз. Передайте одинаковый хеш в `previewNextSequentialNumber` и `setNextSequentialNumber`.

## Примеры

**Пример.** Нумератор с кодом `vendor_module_doc` уже выдавал номера. Код задает следующий номер `100` и выдает его. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null && $numerator->hasSequentialNumber())
{
    $current = $numerator->previewNextSequentialNumber();
    $result = $numerator->setNextSequentialNumber(100, $current);
    if ($result->isSuccess())
    {
        echo $numerator->getNext();
    }
    else
    {
        echo implode(', ', $result->getErrorMessages());
    }
}
```

Код выведет `DOC-00100`.

## Смотрите также

- [Numerator::previewNextSequentialNumber](preview-next-sequential-number.md)
- [Numerator::hasSequentialNumber](has-sequential-number.md)
- [Изменить следующий номер](../../../../advanced/numerator.md#set-next-number)
