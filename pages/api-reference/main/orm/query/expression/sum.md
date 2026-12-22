---
title: Создать поле с суммой Expression::sum
description: Метод Expression::sum создает поле ExpressionField с выражением SUM(%s), которое суммирует значения поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::sum` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `SUM(%s)`. Такое поле суммирует значения поля по строкам выборки или по группе.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function sum($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя числового поля сущности, например `SORT` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_SUM`.

## Примеры

**Пример.** Код суммирует индексы сортировки языков сайта. Аргумент `Query::expr` задает имя поля:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$row = LanguageTable::query()->setSelect([Query::expr('TOTAL')->sum('SORT')])->fetch();

var_dump($row);
```

На сайте с языками, у которых индексы сортировки `1` и `2`, код выведет:

```text
array(1) {
  ["TOTAL"]=>
  string(1) "3"
}
```

## Смотрите также

- [Expression::avg](avg.md)
- [Query::setGroup](../query/set-group.md)
