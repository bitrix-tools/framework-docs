---
title: Получить отдельные значения условия Condition::getAtomicValues
description: Метод Condition::getAtomicValues возвращает значение условия фильтра ORM массивом отдельных значений — для IN, BETWEEN и для одного значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::getAtomicValues` возвращает значения условия массивом, независимо от оператора. Метод нужен, чтобы перебрать значения в одном цикле: список `IN`, две границы `BETWEEN` или одно значение обычного сравнения.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function getAtomicValues()
```

## Возвращаемое значение

Метод возвращает массив:

- если метод [hasMultiValues](has-multi-values.md) возвращает `true`, — само значение условия, массив значений `IN` или две границы `BETWEEN`,
- в остальных случаях — массив из одного элемента со значением условия, например `[null]` для `whereNull` и `[Query]` для подзапроса в `whereIn`.

## Особенности

Метод [Query::setFilterHandlerChains](../../query/set-filter-handler-chains.md) перебирает результат `getAtomicValues` и ищет объекты [ColumnExpression](../expressions/column-expression/index.md). Для каждого такого объекта запрос подключает поле, имя которого возвращает метод [ColumnExpression::getDefinition](../expressions/column-expression/get-definition.md).

## Примеры

**Пример.** Код выводит число отдельных значений каждого условия фильтра:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter =
    Query::filter()
        ->where('LID', 'ru')
        ->whereIn('LID', ['en', 'ru', 'de'])
        ->whereBetween('SORT', 1, 10)
        ->whereIn('LID', LanguageTable::query()->setSelect(['LID']))
;

foreach ($filter->getConditions() as $condition)
{
    echo $condition->getOperator() . ' ' . count($condition->getAtomicValues()) . "\n";
}
```

Код выведет:

```text
= 1
in 3
between 2
in 1
```

Для подзапроса в последнем условии метод вернул массив из одного объекта `Query`.

## Смотрите также

- [Condition::hasMultiValues](has-multi-values.md)
- [Condition::getValue](get-value.md)
