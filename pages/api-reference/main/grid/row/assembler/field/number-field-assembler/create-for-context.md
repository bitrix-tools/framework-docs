---
title: Создать сборщик с региональными настройками запроса NumberFieldAssembler::createForContext
description: Статический метод Grid\Row\Assembler\Field\NumberFieldAssembler::createForContext создает сборщик числовых колонок с региональными настройками текущего или переданного контекста.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `NumberFieldAssembler::createForContext` создает сборщик числовых колонок с региональными настройками контекста. Сборщик выводит числа строкой с разделителями и числом знаков после запятой из этих настроек.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Assembler\Field\NumberFieldAssembler`:

```php
public static function createForContext(bool $isFloat, array $columnIds, ?Settings $settings = null, ?Context $context = null): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isFloat\* | `bool` | Задает тип числа. `true` — дробное число, `false` — целое, сборщик отбрасывает дробную часть |
| columnIds\* | `array` | Задает идентификаторы колонок, которые готовит сборщик |
| settings | `?Bitrix\Main\Grid\Settings` | Задает [настройки грида](../../../../settings/index.md). По умолчанию — `null` |
| context | `?Bitrix\Main\Context` | Задает [контекст](../../../../../context/index.md), из которого метод берет региональные настройки. По умолчанию — текущий контекст приложения |

## Возвращаемое значение

Метод возвращает новый объект сборщика. Если метод вызвали у наследника, объект получит класс наследника.

## Особенности

- Метод берет региональные настройки методом [Context::getCulture](../../../../../context/get-culture.md). Если настройки не заданы, сборщик выводит числа без форматирования.
- Метод получает объект настроек один раз, при создании сборщика. Если позже код заменит объект настроек контекста, сборщик продолжит работать со старым. Сборщик учтет изменения в самом объекте, например вызов `setNumberDecimals`.

## Примеры

**Пример.** Код создает сборщик дробных чисел по региональным настройкам текущего запроса и готовит значение колонки `WEIGHT`:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Grid\Row\Assembler\Field\NumberFieldAssembler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$assembler = NumberFieldAssembler::createForContext(true, ['WEIGHT']);

$rows = $assembler->prepareRows([
    ['id' => 1, 'data' => ['WEIGHT' => '1234567.891']],
]);

$culture = Context::getCurrent()->getCulture();

echo $culture->getNumberDecimals() . PHP_EOL;
echo $rows[0]['columns']['WEIGHT'];
```

Код выведет строки:

```text
2
1 234 567,89
```

Результат зависит от региональных настроек сайта. В примере настройки задают два знака после запятой, запятую в дробной части и пробел между разрядами.

## Смотрите также

- [Context::getCulture](../../../../../context/get-culture.md)
- [Grid\Row\FieldAssembler](../../../field-assembler/index.md)
