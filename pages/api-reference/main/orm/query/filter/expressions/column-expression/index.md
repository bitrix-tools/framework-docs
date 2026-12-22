---
title: ColumnExpression — поле в значении условия фильтра ORM
description: Класс Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression хранит имя поля, которое стоит в значении условия фильтра ORM. Так фильтр сравнивает поле с другим полем.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Query\Filter\Expressions`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ColumnExpression` хранит имя поля, которое стоит в значении условия фильтра. По объекту запрос отличает поле от обычного значения. Запрос передаст в SQL строку `'CULTURE_ID'` как значение, а объект `new ColumnExpression('CULTURE_ID')` — как поле ORM-класса.

Метод [ConditionTree::whereColumn](../../condition-tree/where-column.md) создает объект сам, как и метод [Join::on](../../../join/on.md) в условиях связи. Создайте объект в коде в трех случаях:

- в методе [where](../../condition-tree/where.md), если поле сравнивают с другим полем,
- в списке `whereIn`, если элемент списка — поле,
- в условии связи [Reference](../../../../fields/relations/reference/index.md), которое добавляет метод `where`.

В условии связи префикс `this.` в имени обозначает текущий ORM-класс, а `ref.` — связанный.

**Пример.** Код сравнивает поле `SORT` с полем `CULTURE_ID`:

```php
use Bitrix\Main\ORM\Query\Filter\Expressions\ColumnExpression;
use Bitrix\Main\ORM\Query\Query;

$filter = Query::filter()->where('SORT', '>', new ColumnExpression('CULTURE_ID'));
```

В массиве фильтра для [ConditionTree::createFromArray](../../condition-tree/create-from-array.md) поле в значении записывают ключом `column`, например `['SORT', '=', ['column' => 'CULTURE_ID']]`. Метод сам создает объект `ColumnExpression`.

Старое имя класса `Bitrix\Main\Entity\Query\Filter\Expression\Column` работает как псевдоним.

Подробнее — в статье [Получение данных](../../../../../../../orm/querying-data.md#orm-filter).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект с именем поля | |
| [getDefinition](get-definition.md) | Возвращает имя поля | |
| [setDefinition](set-definition.md) | Задает имя поля | |

## Наследование {#inheritance}

Класс наследует `Bitrix\Main\ORM\Query\Filter\Expressions\Expression` — пустой базовый класс выражений фильтра. Класс `Expression` не объявляет методов. Класс `NullExpression` наследует тот же базовый класс. Запрос заменяет значение `null` объектом `NullExpression`, когда строит SQL.

При клонировании условие [Condition](../../condition/index.md) копирует объекты `Expression` в своем значении. Поэтому копия условия не делит объект `ColumnExpression` с исходным условием.

## Смотрите также

- [ConditionTree::whereColumn](../../condition-tree/where-column.md)
- [Condition::getValue](../../condition/get-value.md)
- [Join::on](../../../join/on.md)
- [Получение данных](../../../../../../../orm/querying-data.md#orm-filter)
