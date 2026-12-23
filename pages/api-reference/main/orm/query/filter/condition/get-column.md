---
title: Получить поле условия Condition::getColumn
description: Метод Condition::getColumn возвращает поле условия фильтра ORM — имя поля, объект поля или null для условия без поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::getColumn` возвращает поле условия в том виде, в каком его передали в конструктор или в метод [setColumn](set-column.md). Метод нужен, чтобы найти в готовом фильтре условие по нужному полю.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function getColumn()
```

## Возвращаемое значение

Метод возвращает одно из значений:

- строку — имя поля или цепочку через точку, например `GROUP.NAME`,
- объект поля [`Bitrix\Main\ORM\Fields\Field`](../../../fields/field/index.md), например поле [ExpressionField](../../../fields/expression-field/index.md) со случайным именем `TMP_…`, которое записывает метод [ConditionTree::whereExpr](../condition-tree/where-expr.md),
- `null`, если у условия нет поля, например в условии `EXISTS` из метода [ConditionTree::whereExists](../condition-tree/where-exists.md).

## Особенности

- Если поле передали объектом [ColumnExpression](../expressions/column-expression/index.md), метод возвращает этот объект. Метод [getDefinition](get-definition.md) возвращает имя поля из этого объекта.
- Когда запрос строит SQL, он заменяет объект поля в условии именем поля. После этого для условия из `whereExpr` метод возвращает строку `TMP_…`. Подробнее — на странице [getDefinition](get-definition.md).

## Примеры

**Пример.** Код выводит поле каждого условия фильтра. Код не выполняет запросы:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Fields\Field;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter =
    Query::filter()
        ->where('LID', 'ru')
        ->whereExpr('%s > 0', ['SORT'])
        ->whereExists(LanguageTable::query()->setSelect(['LID']))
;

foreach ($filter->getConditions() as $condition)
{
    $column = $condition->getColumn();

    if ($column instanceof Field)
    {
        echo get_class($column) . "\n";
    }
    else
    {
        echo var_export($column, true) . "\n";
    }
}
```

Код выведет:

```text
'LID'
Bitrix\Main\ORM\Fields\ExpressionField
NULL
```

## Смотрите также

- [Condition::setColumn](set-column.md)
- [Condition::getDefinition](get-definition.md)
- [ConditionTree::getConditions](../condition-tree/get-conditions.md)
