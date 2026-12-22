---
title: Создать поле с наименьшим значением Expression::min
description: Метод Expression::min создает поле ExpressionField с выражением MIN(%s), которое находит наименьшее значение поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::min` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `MIN(%s)`. Такое поле находит наименьшее значение поля по строкам выборки или по группе.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function min($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя поля сущности, например `SORT` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_MIN`.

## Примеры

**Пример.** Код находит наименьший и наибольший индекс сортировки среди языков сайта:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$row =
    LanguageTable::query()
        ->setSelect([
            'FIRST' => Query::expr()->min('SORT'),
            'LAST' => Query::expr()->max('SORT'),
        ])
        ->fetch()
;

echo $row['FIRST'] . '-' . $row['LAST'];
```

На сайте с языками, у которых индексы сортировки `1` и `2`, код выведет `1-2`.

## Смотрите также

- [Expression::max](max.md)
- [Query::setGroup](../query/set-group.md)
