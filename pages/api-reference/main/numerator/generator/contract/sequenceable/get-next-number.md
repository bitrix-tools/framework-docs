---
title: Посмотреть следующее значение счетчика Sequenceable::getNextNumber
description: Метод интерфейса Sequenceable::getNextNumber возвращает следующее значение счетчика нумератора для предпросмотра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sequenceable::getNextNumber` возвращает следующее значение счетчика нумератора. Нумератор вызывает метод в [Numerator::previewNextSequentialNumber](../../../numerator/preview-next-sequential-number.md), чтобы показать значение и не выдать номер.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\Sequenceable`:

```php
public function getNextNumber($numeratorId);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int\|null` | Задает идентификатор нумератора. Нумератор передает свой идентификатор, до сохранения — `null` |

## Возвращаемое значение

Метод возвращает следующее значение счетчика. Интерфейс не задает тип значения. Метод `Numerator::previewNextSequentialNumber` возвращает это значение без изменений.

| Реализация | Что возвращает |
| --- | --- |
| [SequentNumberGenerator::getNextNumber](../../sequent-number-generator/get-next-number.md) | Значение счетчика из базы данных или `start`, если номер еще не выдавался. Если `numeratorId` пустой — `null`. Сброс счетчика по `periodicBy` метод не учитывает, поэтому после смены периода выданный номер может отличаться от этого значения |

## Примеры

**Пример.** Код дважды выводит следующее значение счетчика нумератора с кодом `vendor_module_doc`. Нумератор вызывает `getNextNumber` у генератора `SequentNumberGenerator`, и значение не меняется. Нумератор создан в примере на странице [Numerator](../../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    var_dump($numerator->previewNextSequentialNumber());
    var_dump($numerator->previewNextSequentialNumber());
}
```

Для нового нумератора код выведет `int(1)` дважды.

## Смотрите также

- [Sequenceable::setNextNumber](set-next-number.md)
- [Numerator::previewNextSequentialNumber](../../../numerator/preview-next-sequential-number.md)
