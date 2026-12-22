---
title: Создать поле для значения условия ColumnExpression::__construct
description: Конструктор ColumnExpression::__construct создает объект с именем поля, которое стоит в значении условия фильтра ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ColumnExpression::__construct` создает объект с именем поля. Объект передают значением условия фильтра, чтобы сравнить одно поле с другим.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression`:

```php
public function __construct($definition)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| definition\* | `string` | Задает имя поля или цепочку через точку, например `GROUP.NAME`. В условии связи [Reference](../../../../fields/relations/reference/index.md) имя начинается с префикса `this.` или `ref.` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

- Конструктор не проверяет имя поля. Если у ORM-класса нет такого поля, запрос выбросит исключение `Bitrix\Main\SystemException`, когда начнет строить SQL.
- Если объект указывает на вычисляемое поле [ExpressionField](../../../../fields/expression-field/index.md) из описания ORM-класса, а в выборке этого поля нет, запрос строит SQL без псевдонима таблицы — ``` ``.`LID` ```. Так происходит, например, с полем `ID` у `LanguageTable`. Добавьте вычисляемое поле в выборку `setSelect` — тогда запрос подставит псевдоним таблицы. Если вычисляемое поле стоит в условии первым аргументом или код зарегистрировал его методом `registerRuntimeField`, запрос тоже подставляет псевдоним.

## Примеры

**Пример.** Код сравнивает поле со списком из другого поля и числа и выводит часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sql =
    LanguageTable::query()
        ->setSelect(['LID'])
        ->whereIn('SORT', [new ColumnExpression('CULTURE_ID'), 5])
        ->getQuery()
;

echo strstr($sql, 'WHERE');
```

Код выведет:

```text
WHERE `main_localization_language`.`SORT` IN (`main_localization_language`.`CULTURE_ID`, 5)
```

## Смотрите также

- [ConditionTree::whereColumn](../../condition-tree/where-column.md)
- [ColumnExpression::getDefinition](get-definition.md)
