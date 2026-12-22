---
title: Получить значение условия Condition::getValue
description: Метод Condition::getValue возвращает значение условия фильтра ORM — скалярное значение, массив, null или объект выражения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::getValue` возвращает значение условия в том виде, в каком его передали в конструктор или в метод [setValue](set-value.md). Метод нужен, чтобы прочитать значение готового условия, например список в условии `IN`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function getValue()
```

## Возвращаемое значение

Тип значения зависит от того, какой метод добавил условие:

| Метод дерева | Значение |
| --- | --- |
| [where](../condition-tree/where.md) | Значение, которое передали в метод. Если передали только поле — `true` |
| [whereNull](../condition-tree/where-null.md), [whereNotNull](../condition-tree/where-not-null.md) | `null` |
| [whereIn](../condition-tree/where-in.md) | Массив значений, подзапрос `Query` или `SqlExpression` |
| [whereBetween](../condition-tree/where-between.md) | Массив из двух границ |
| [whereColumn](../condition-tree/where-column.md) | Объект [ColumnExpression](../expressions/column-expression/index.md) с именем второго поля |
| [whereExists](../condition-tree/where-exists.md) | Подзапрос `Query` или `SqlExpression` |
| [whereExpr](../condition-tree/where-expr.md) | `true` |

Значения по операторам — в разделе [Операторы и значения](index.md#operators).

## Особенности

Чтобы перебрать значения условия одинаково для любого оператора, используйте метод [getAtomicValues](get-atomic-values.md). Метод `getAtomicValues` возвращает массив и для одного значения.

## Примеры

**Пример.** Код выводит значения условий фильтра. Для условия `whereColumn` код выводит имя второго поля:

```php
<?php
use Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter =
    Query::filter()
        ->where('ACTIVE')
        ->whereIn('LID', ['en', 'ru'])
        ->whereColumn('SORT', 'CULTURE_ID')
;

foreach ($filter->getConditions() as $condition)
{
    $value = $condition->getValue();

    if ($value instanceof ColumnExpression)
    {
        echo 'column ' . $value->getDefinition() . "\n";
    }
    else
    {
        echo var_export($value, true) . "\n";
    }
}
```

Код выведет:

```text
true
array (
  0 => 'en',
  1 => 'ru',
)
column CULTURE_ID
```

## Смотрите также

- [Condition::setValue](set-value.md)
- [Condition::getAtomicValues](get-atomic-values.md)
