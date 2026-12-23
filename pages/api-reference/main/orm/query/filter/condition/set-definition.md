---
title: Задать определение поля условия Condition::setDefinition
description: Метод Condition::setDefinition заменяет поле условия фильтра ORM. Метод вызывает setColumn с тем же аргументом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::setDefinition` заменяет поле условия. Для этого метод вызывает [setColumn](set-column.md) с тем же аргументом. Пара методов `getDefinition` и `setDefinition` нужна запросу, когда он заменяет объект поля в условии именем поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function setDefinition($definition)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| definition\* | `string`, [`Bitrix\Main\ORM\Fields\Field`](../../../fields/field/index.md) или `null` | Задает поле — имя поля, цепочку через точку или объект поля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет поле условия целиком. Если поле условия было объектом [ColumnExpression](../expressions/column-expression/index.md), после вызова в условии остается переданное значение, а не объект с новым именем.
- Метод [Query::setFilterHandlerChains](../../query/set-filter-handler-chains.md) вызывает `setDefinition`, когда строит SQL. Подробнее — на странице [getDefinition](get-definition.md).

## Примеры

**Пример.** Код создает условие, в котором поле — объект [ColumnExpression](../expressions/column-expression/index.md), и заменяет поле строкой. Затем код выводит поле условия и часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Filter\Condition;
use Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$condition = new Condition(new ColumnExpression('LID'), '=', 'ru');
echo $condition->getDefinition() . "\n";

$condition->setDefinition('CODE');
echo var_export($condition->getColumn(), true) . "\n";

$sql =
    LanguageTable::query()
        ->setSelect(['LID'])
        ->where(Query::filter()->addCondition($condition))
        ->getQuery()
;

echo strstr($sql, 'WHERE');
```

Код выведет:

```text
LID
'CODE'
WHERE `main_localization_language`.`CODE` = 'ru'
```

После вызова `setDefinition` поле условия — строка `CODE`, а не объект `ColumnExpression`.

## Смотрите также

- [Condition::getDefinition](get-definition.md)
- [Condition::setColumn](set-column.md)
