---
title: Condition — одиночное условие фильтра ORM
description: Класс Bitrix\Main\ORM\Query\Filter\Condition хранит одно условие фильтра ORM — поле, оператор и значение. Дерево ConditionTree собирает такие условия.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Query\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Condition` хранит одно условие фильтра ORM — поле, оператор и значение. Методы `where*` дерева [ConditionTree](../condition-tree/index.md) создают объекты условий, а метод [getConditions](../condition-tree/get-conditions.md) возвращает их вместе с вложенными деревьями.

Класс нужен, чтобы разобрать или изменить готовый фильтр, например фильтр, который собрал обработчик события. Методы `get*` читают части условия, а методы `set*` меняют их на месте. Готовое условие можно передать в метод [addCondition](../condition-tree/add-condition.md) или [where](../condition-tree/where.md) другого дерева.

**Пример.** Код создает условие на список языков и добавляет его в фильтр:

```php
use Bitrix\Main\ORM\Query\Filter\Condition;
use Bitrix\Main\ORM\Query\Query;

$filter = Query::filter()->addCondition(new Condition('LID', 'in', ['en', 'ru']));
```

Класс не проверяет оператор и значение. Метод [ConditionTree::where](../condition-tree/where.md) с полем, оператором и значением проверяет оператор и выбрасывает исключение, если оператор неизвестен. Конструктор и сеттеры класса принимают любое значение. Ошибка в условии проявится, только когда запрос построит SQL или выполнит его.

Старое имя класса `Bitrix\Main\Entity\Query\Filter\Condition` работает как псевдоним.

Подробнее о фильтрах — в статье [Получение данных](../../../../../../orm/querying-data.md#orm-filter).

## Методы класса {#methods}

### Части условия

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает условие из поля, оператора и значения | |
| [getColumn](get-column.md) | Возвращает поле условия | |
| [setColumn](set-column.md) | Задает поле условия | |
| [getOperator](get-operator.md) | Возвращает оператор условия | |
| [setOperator](set-operator.md) | Задает оператор условия | |
| [getValue](get-value.md) | Возвращает значение условия | |
| [setValue](set-value.md) | Задает значение условия | |

### Значения и определение поля

| Метод | Описание | С версии |
| --- | --- | --- |
| [getAtomicValues](get-atomic-values.md) | Возвращает значение условия как массив отдельных значений | |
| [hasMultiValues](has-multi-values.md) | Проверяет, содержит ли условие несколько значений | |
| [getDefinition](get-definition.md) | Возвращает определение поля условия | |
| [setDefinition](set-definition.md) | Задает определение поля условия | |

У метода `__clone` нет своей страницы. PHP сам вызывает его при клонировании условия. Метод копирует объекты поля и выражений в значении, чтобы копия не делила их с исходным условием.

## Операторы и значения {#operators}

Оператор — ключ массива, который возвращает метод `Bitrix\Main\ORM\Query\Filter\Operator::get()`. Буквенные операторы пишите в нижнем регистре — `'in'`, а не `'IN'`.

#|
|| **Оператор** | **Значение** | **SQL** ||
|| `=` | Скалярное значение, `null`, [ColumnExpression](../expressions/column-expression/index.md) или [SqlExpression](../../../../db/sql-expression/index.md) | `=`. Для `null` — `IS NULL` ||
|| `<>`, `!=` | Скалярное значение, `null`, [ColumnExpression](../expressions/column-expression/index.md) или `SqlExpression` | `<>`. Для `null` — `IS NOT NULL` ||
|| `<`, `<=`, `>`, `>=` | Скалярное значение, `ColumnExpression` или `SqlExpression` | Тот же оператор ||
|| `in` | Массив значений, подзапрос `Query` или `SqlExpression`. Элемент массива может быть объектом `ColumnExpression` | `IN (…)` ||
|| `between` | Массив из двух значений — нижней и верхней границы | `BETWEEN … AND …` ||
|| `like` | Строка-шаблон | Метод [SqlHelper::getIlikeOperator](../../../../db/sql-helper/get-ilike-operator.md) строит оператор. В MySQL — `LIKE` ||
|| `exists` | Подзапрос `Query` или `SqlExpression`. Поле условия — `null` | `EXISTS (…)` ||
|| `match` | Строка полнотекстового поиска | Метод [SqlHelper::getMatchFunction](../../../../db/sql-helper/get-match-function.md) строит выражение ||
|| `expr` | `true`. Значение в SQL не попадает | Выражение поля. Поле условия — объект [ExpressionField](../../../fields/expression-field/index.md) ||
|#

Когда запрос строит SQL, дерево условий преобразует скалярное значение методом `convertValueToDb` поля условия. Например, для булева поля `ACTIVE` значение `true` попадает в SQL как `'Y'`. Дерево не передает в метод `convertValueToDb` значения `ColumnExpression`, `SqlExpression` и `Query`.

## Смотрите также

- [ConditionTree](../condition-tree/index.md)
- [ConditionTree::getConditions](../condition-tree/get-conditions.md)
- [ColumnExpression](../expressions/column-expression/index.md)
- [Получение данных](../../../../../../orm/querying-data.md#orm-filter)
