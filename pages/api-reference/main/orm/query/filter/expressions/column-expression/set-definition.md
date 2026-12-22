---
title: Задать имя поля ColumnExpression::setDefinition
description: Метод ColumnExpression::setDefinition заменяет имя поля, которое хранит объект в значении условия фильтра ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ColumnExpression::setDefinition` заменяет имя поля в объекте. Метод нужен, чтобы в готовом условии сравнить поле с другим полем, не пересоздавая условие.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression`:

```php
public function setDefinition($definition)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| definition\* | `string` | Задает имя поля или цепочку через точку |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет имя поля. Если у ORM-класса нет такого поля, запрос выбросит исключение `Bitrix\Main\SystemException`, когда начнет строить SQL.

## Примеры

**Пример.** Код меняет второе поле в условии `whereColumn` и выводит часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Query::filter()->whereColumn('CODE', 'LID');
$filter->getConditions()[0]->getValue()->setDefinition('NAME');

$sql =
    LanguageTable::query()
        ->setSelect(['LID'])
        ->where($filter)
        ->getQuery()
;

echo strstr($sql, 'WHERE');
```

Код выведет:

```text
WHERE `main_localization_language`.`CODE` = `main_localization_language`.`NAME`
```

## Смотрите также

- [ColumnExpression::getDefinition](get-definition.md)
- [ConditionTree::whereColumn](../../condition-tree/where-column.md)
