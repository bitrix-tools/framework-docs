---
title: Задать следующее значение счетчика Sequenceable::setNextNumber
description: Метод интерфейса Sequenceable::setNextNumber записывает в счетчик нумератора следующее значение и возвращает результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sequenceable::setNextNumber` записывает в счетчик нумератора следующее значение. Нумератор вызывает метод в [Numerator::setNextSequentialNumber](../../../numerator/set-next-sequential-number.md) и возвращает его результат.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\Sequenceable`:

```php
public function setNextNumber($numeratorId, $newNumber, $whereNumber);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int\|null` | Задает идентификатор нумератора. Нумератор передает свой идентификатор, до сохранения — `null` |
| newNumber\* | `int` | Задает следующее значение счетчика |
| whereNumber\* | `int\|null` | Задает ожидаемое текущее значение счетчика. Нумератор передает `null`, если значение не передали в `setNextSequentialNumber`. При `null` или `0` реализация `SequentNumberGenerator` меняет счетчик без сравнения |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result`. Если метод не записал значение, результат содержит ошибку.

| Реализация | Когда результат содержит ошибку |
| --- | --- |
| [SequentNumberGenerator::setNextNumber](../../sequent-number-generator/set-next-number.md) | Номер для счетчика еще не выдавался, значение счетчика не совпало с `whereNumber` или в MySQL новое значение совпадает с текущим |

## Примеры

**Пример.** Нумератор с кодом `vendor_module_doc` уже выдавал номера. Код задает следующее значение счетчика `500` и выдает номер. Нумератор вызывает `setNextNumber` у генератора `SequentNumberGenerator`. Нумератор создан в примере на странице [Numerator](../../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $result = $numerator->setNextSequentialNumber(500);
    if ($result->isSuccess())
    {
        echo Numerator::loadByCode('vendor_module_doc')->getNext();
    }
    else
    {
        echo implode(', ', $result->getErrorMessages());
    }
}
```

Код выведет `DOC-00500`.

## Смотрите также

- [Sequenceable::getNextNumber](get-next-number.md)
- [Numerator::setNextSequentialNumber](../../../numerator/set-next-sequential-number.md)
