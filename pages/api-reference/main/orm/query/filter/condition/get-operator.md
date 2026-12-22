---
title: Получить оператор условия Condition::getOperator
description: Метод Condition::getOperator возвращает оператор условия фильтра ORM, например =, in или between.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::getOperator` возвращает оператор условия, например `=`, `in` или `between`. По оператору код определяет, как читать значение условия.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function getOperator()
```

## Возвращаемое значение

Метод возвращает строку — оператор в том виде, в каком его передали в конструктор или в метод [setOperator](set-operator.md). Список операторов — в разделе [Операторы и значения](index.md#operators).

## Особенности

Методы `where*` записывают оператор в условие так:

- [whereNull](../condition-tree/where-null.md) — оператор `=` и значение `null`,
- [whereNotNull](../condition-tree/where-not-null.md) — оператор `<>` и значение `null`,
- [where](../condition-tree/where.md) с одним аргументом — оператор `=` и значение `true`,
- [whereExpr](../condition-tree/where-expr.md) — оператор `expr`.

Методы с отрицанием, например `whereNotIn`, добавляют вложенное дерево, а не условие. У дерева нет метода `getOperator`.

## Примеры

**Пример.** Код выводит операторы условий фильтра:

```php
<?php
use Bitrix\Main\ORM\Query\Filter\Condition;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter =
    Query::filter()
        ->where('SORT', '>', 1)
        ->whereBetween('SORT', 1, 10)
        ->whereNull('CODE')
        ->whereNotIn('LID', ['en'])
;

foreach ($filter->getConditions() as $condition)
{
    if ($condition instanceof Condition)
    {
        echo $condition->getColumn() . ' ' . $condition->getOperator() . "\n";
    }
}
```

Код выведет:

```text
SORT >
SORT between
CODE =
```

Код не вывел условие `whereNotIn`, потому что метод `whereNotIn` добавил его вложенным деревом.

## Смотрите также

- [Condition::setOperator](set-operator.md)
- [Condition::getValue](get-value.md)
