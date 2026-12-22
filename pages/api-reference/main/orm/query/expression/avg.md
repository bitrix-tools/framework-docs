---
title: Создать поле со средним значением Expression::avg
description: Метод Expression::avg создает поле ExpressionField с выражением AVG(%s), которое вычисляет среднее значение поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::avg` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `AVG(%s)`. Такое поле вычисляет среднее значение поля по строкам выборки или по группе.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function avg($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя числового поля сущности, например `SORT` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_AVG`.

## Примеры

**Пример.** Код вычисляет средний индекс сортировки языков сайта:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$row = LanguageTable::query()->setSelect(['AVG_SORT' => Query::expr()->avg('SORT')])->fetch();

var_dump($row['AVG_SORT']);
```

На сайте с MySQL и языками, у которых индексы сортировки `1` и `2`, код выведет `string(6) "1.5000"`.

База данных вернула среднее значение строкой с четырьмя знаками после точки. Если со значением нужно считать, приведите его к числу, например `(float) $row['AVG_SORT']`.

## Смотрите также

- [Expression::sum](sum.md)
- [Query::setGroup](../query/set-group.md)
