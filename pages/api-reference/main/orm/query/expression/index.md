---
title: Expression — короткая запись полей-выражений ORM
description: Класс Bitrix\Main\ORM\Query\Expression создает поля ExpressionField с SQL-функциями COUNT, SUM, MIN, MAX, AVG, LENGTH, LOWER, UPPER и CONCAT одним вызовом.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Query`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Expression` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с частой SQL-функцией одним вызовом. Вызов `Query::expr('CNT')->count('ID')` заменяет запись `new ExpressionField('CNT', 'COUNT(%s)', 'ID')`. Для выражения, которого нет среди методов класса, создавайте `ExpressionField` конструктором.

Метод [Query::expr](../query/expr.md) возвращает объект класса — один общий объект на все вызовы. При каждом вызове метод записывает в объект имя из своего аргумента. Объект можно создать и конструктором `new Expression()` без аргументов — тогда имя задает метод [setAlias](set-alias.md).

Код передает поле из метода класса в запрос так же, как любое `ExpressionField`:

- в `select` — ключ массива задает имя колонки результата, например `['CNT' => Query::expr()->count('ID')]`,
- в `runtime` или в метод [Query::registerRuntimeField](../query/register-runtime-field.md) — тогда код обращается к полю по имени из `Query::expr('NAME')`,
- первым аргументом метода `where` — имя поля в условии не нужно, например `->where(Query::expr()->length('NAME'), '>', 3)`.

Подробнее — в статье [Выборка данных](../../../../../orm/querying-data.md#runtime).

## Имя поля

Каждый метод создает поле с именем из свойства `alias`. Если имя не задано, метод создает временное имя вызовом [getTmpName](get-tmp-name.md), например `A3HRRZB_COUNT`. Такое имя меняется от вызова к вызову, поэтому в `select` задавайте имя ключом массива или аргументом `Query::expr`.

| Свойство | Тип | Описание |
| --- | --- | --- |
| `alias` | `string` или `null` | Имя следующих полей, которые создадут методы объекта. Метод [setAlias](set-alias.md) и метод [Query::expr](../query/expr.md) записывают в свойство новое имя |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [setAlias](set-alias.md) | Задает имя следующих полей-выражений | |
| [count](count.md) | Создает поле с функцией `COUNT` | |
| [countDistinct](count-distinct.md) | Создает поле с функцией `COUNT(DISTINCT …)` | |
| [sum](sum.md) | Создает поле с функцией `SUM` | |
| [min](min.md) | Создает поле с функцией `MIN` | |
| [avg](avg.md) | Создает поле с функцией `AVG` | |
| [max](max.md) | Создает поле с функцией `MAX` | |
| [length](length.md) | Создает поле с функцией длины строки | |
| [lower](lower.md) | Создает поле с функцией `LOWER` | |
| [upper](upper.md) | Создает поле с функцией `UPPER` | |
| [concat](concat.md) | Создает поле, которое склеивает значения нескольких полей | |
| [getTmpName](get-tmp-name.md) | Возвращает случайное временное имя поля | |

Шаблоны выражений, которые создают методы:

| Метод | Выражение в `ExpressionField` |
| --- | --- |
| `count('ID')` | `COUNT(%s)` |
| `count('*')` | `COUNT(*)` |
| `countDistinct('ID')` | `COUNT(DISTINCT %s)` |
| `sum('ID')` | `SUM(%s)` |
| `min('ID')` | `MIN(%s)` |
| `avg('ID')` | `AVG(%s)` |
| `max('ID')` | `MAX(%s)` |
| `length('NAME')` | Функция длины из `SqlHelper`, в MySQL — `LENGTH(%s)` |
| `lower('NAME')` | `LOWER(%s)` |
| `upper('NAME')` | `UPPER(%s)` |
| `concat('A', 'B')` | Функция склейки из `SqlHelper`, в MySQL — `CONCAT(%s, %s)` |

ORM подставляет вместо `%s` колонку поля, имя которого передали в метод. Поле можно указать и через связь, например `CULTURE.NAME`.

Если в `select` есть поле с функцией `COUNT`, `SUM`, `MIN`, `AVG` или `MAX`, ORM сама группирует выборку по остальным полям `select`. Метод `fetch` в MySQL возвращает значения таких полей строками, как и значения обычных полей сущности. Тип значения, который задает метод [ExpressionField::configureValueType](../../fields/expression-field/configure-value-type.md), этого не меняет.

**Пример.** Код считает языки сайта по признаку активности и находит наименьший индекс сортировки:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows =
    LanguageTable::query()
        ->setSelect([
            'ACTIVE',
            'CNT' => Query::expr()->count('LID'),
            'MIN_SORT' => Query::expr()->min('SORT'),
        ])
        ->fetchAll()
;

foreach ($rows as $row)
{
    echo $row['ACTIVE'] . ': ' . $row['CNT'] . ', ' . $row['MIN_SORT'] . "\n";
}
```

На сайте с двумя активными языками код выведет:

```text
Y: 2, 1
```

Запрос сгруппировал строки по полю `ACTIVE`, потому что в `select` есть агрегатные функции.

## Смотрите также

- [Query::expr](../query/expr.md)
- [ExpressionField](../../fields/expression-field/index.md)
- [Query::registerRuntimeField](../query/register-runtime-field.md)
- [ConditionTree::where](../filter/condition-tree/where.md)
- [Построитель запросов](../../../../../orm/query-builder.md#runtime-fields)
