---
title: Создать условие Condition::__construct
description: Конструктор Condition::__construct создает одиночное условие фильтра ORM из поля, оператора и значения. Конструктор не проверяет аргументы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Condition::__construct` создает условие фильтра из поля, оператора и значения. Обычно условия создают методы `where*` дерева [ConditionTree](../condition-tree/index.md). Конструктор вызывают, чтобы собрать условие заранее и передать его в метод [addCondition](../condition-tree/add-condition.md) или [replaceCondition](../condition-tree/replace-condition.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function __construct($column, $operator, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| column\* | `string`, [`Bitrix\Main\ORM\Fields\Field`](../../../fields/field/index.md) или `null` | Задает поле. Строка — имя поля или цепочка через точку, например `GROUP.NAME`. Если передать объект поля, например [ExpressionField](../../../fields/expression-field/index.md), запрос зарегистрирует его как runtime-поле. Для оператора `exists` передайте `null` |
| operator\* | `string` | Задает оператор, например `=`, `in` или `between`. Список операторов — в разделе [Операторы и значения](index.md#operators) |
| value\* | `mixed` | Задает значение. Какие значения подходят для оператора — в разделе [Операторы и значения](index.md#operators) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Особенности

- Конструктор сохраняет аргументы как есть и ничего не проверяет. Метод [ConditionTree::where](../condition-tree/where.md) с тремя аргументами создает такое же условие, но сначала проверяет оператор.
- Если оператор неизвестен или записан в верхнем регистре, например `'IN'`, запрос завершится ошибкой, когда начнет строить SQL.

## Примеры

**Пример.** Код создает условие на список языков, добавляет его в фильтр и выводит часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Filter\Condition;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Query::filter()->addCondition(new Condition('LID', 'in', ['en', 'ru']));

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
WHERE `main_localization_language`.`LID` IN ('en', 'ru')
```

## Смотрите также

- [ConditionTree::addCondition](../condition-tree/add-condition.md)
- [ConditionTree::where](../condition-tree/where.md)
- [Condition::setOperator](set-operator.md)
