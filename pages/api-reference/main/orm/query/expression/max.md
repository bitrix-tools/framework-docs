---
title: Создать поле с наибольшим значением Expression::max
description: Метод Expression::max создает поле ExpressionField с выражением MAX(%s), которое находит наибольшее значение поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::max` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `MAX(%s)`. Такое поле находит наибольшее значение поля по строкам выборки или по группе.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function max($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя поля сущности, например `SORT` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_MAX`.

## Примеры

**Пример.** Код находит наибольший индекс сортировки отдельно для активных и неактивных языков:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows = LanguageTable::query()->setSelect(['ACTIVE', 'MAX_SORT' => Query::expr()->max('SORT')])->fetchAll();

foreach ($rows as $row)
{
    echo $row['ACTIVE'] . ': ' . $row['MAX_SORT'] . "\n";
}
```

На сайте с двумя активными языками, у которых индексы сортировки `1` и `2`, код выведет:

```text
Y: 2
```

Запрос сгруппировал языки по полю `ACTIVE`. Неактивных языков на сайте нет, поэтому строка одна.

## Смотрите также

- [Expression::min](min.md)
- [Query::setGroup](../query/set-group.md)
