---
title: Grid\Row\Assembler\Field\NumberFieldAssembler — сборщик числовых колонок грида
description: Класс Bitrix\Main\Grid\Row\Assembler\Field\NumberFieldAssembler выводит в колонках грида целые или дробные числа и может форматировать их по региональным настройкам.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row\Assembler\Field`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `NumberFieldAssembler` — готовый [сборщик колонок](../../../field-assembler/index.md) для чисел. Сборщик приводит значения указанных колонок к целому или дробному числу. Если передать региональные настройки, сборщик выводит число строкой с разделителями разрядов и дробной части.

Объект сборщика передайте в сборщик строк [RowAssembler](../../../row-assembler/index.md) — так же, как другие сборщики колонок.

Создайте сборщик одним из двух способов:

- конструктором — если региональные настройки не нужны или вы задаете их сами,
- методом [createForContext](create-for-context.md) — если число нужно оформить по региональным настройкам текущего запроса.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [createForContext](create-for-context.md) | Создает сборщик с региональными настройками текущего запроса | |

## Чем отличается эта реализация {#implementation}

| Метод | Чем отличается эта реализация |
| --- | --- |
| `__construct(bool $isFloat, array $columnIds, ?Settings $settings = null, ?Culture $culture = null)` | Принимает два дополнительных аргумента. Первый аргумент `isFloat` выбирает целое или дробное число. Последний аргумент `culture` — объект региональных настроек `Bitrix\Main\Context\Culture`. Конструктор передает в конструктор родителя идентификаторы колонок и [настройки грида](../../../../settings/index.md) |

## Как сборщик готовит значение {#values}

| Значение в `data` | Значение ячейки без региональных настроек | Значение ячейки с региональными настройками |
| --- | --- | --- |
| `null` или нет ключа | `null` | `null` |
| Не число, например `abc` | `0` для целого числа, `0.0` для дробного | `0` для целого числа, `0.0` для дробного — без форматирования |
| Число или числовая строка | Число типа `int` или `float` | Строка, оформленная функцией PHP `number_format` |

С региональными настройками сборщик берет из них число знаков после запятой, разделитель дробной части и разделитель разрядов. Число знаков действует и для целых чисел. Если в настройках два знака, сборщик выводит целое `5` как `5,00` или `5.00`.

Если `isFloat` равен `false`, сборщик отбрасывает дробную часть. Для `7.9` ячейка получит `7`.

## Наследование {#inheritance}

Класс наследует [Grid\Row\FieldAssembler](../../../field-assembler/index.md). Методы [getColumnIds](../../../field-assembler/get-column-ids.md), [clone](../../../field-assembler/clone.md) и [prepareRows](../../../field-assembler/prepare-rows.md) работают как в родителе.

## Примеры

**Пример.** Один сборщик выводит целые числа без форматирования, другой — дробные числа по региональным настройкам. Код создает объект настроек в памяти и не сохраняет его:

```php
<?php
use Bitrix\Main\Context\Culture;
use Bitrix\Main\Grid\Row\Assembler\Field\NumberFieldAssembler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$culture = new Culture();
$culture->setNumberDecimals(2);
$culture->setNumberDecimalSeparator(',');
$culture->setNumberThousandsSeparator(' ');

$quantityAssembler = new NumberFieldAssembler(false, ['ID', 'QUANTITY']);
$weightAssembler = new NumberFieldAssembler(true, ['WEIGHT'], null, $culture);

$rows = [
    ['id' => 1, 'data' => ['ID' => '1', 'QUANTITY' => '7.9', 'WEIGHT' => '1234.5']],
    ['id' => 2, 'data' => ['ID' => '2', 'QUANTITY' => 'none', 'WEIGHT' => null]],
];

$rows = $quantityAssembler->prepareRows($rows);
$rows = $weightAssembler->prepareRows($rows);

foreach ($rows as $row)
{
    var_dump($row['columns']['QUANTITY'], $row['columns']['WEIGHT']);
}
```

Код выведет строки:

```text
int(7)
string(8) "1 234,50"
int(0)
NULL
```

## Смотрите также

- [Grid\Row\FieldAssembler](../../../field-assembler/index.md)
- [Grid\Row\RowAssembler](../../../row-assembler/index.md)
- [Context::getCulture](../../../../../context/get-culture.md)
