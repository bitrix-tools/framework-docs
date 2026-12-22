---
title: Создать поле с подсчетом разных значений Expression::countDistinct
description: Метод Expression::countDistinct создает поле ExpressionField с выражением COUNT(DISTINCT %s), которое считает разные значения поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::countDistinct` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `COUNT(DISTINCT %s)`. Такое поле считает разные значения поля, а не строки.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function countDistinct($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя поля сущности, например `ACTIVE` или `CULTURE.NAME` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_COUNT_DISTINCT`.

## Примеры

**Пример.** Код считает языки сайта и разные значения признака активности:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$row =
    LanguageTable::query()
        ->setSelect([
            'LANGUAGES' => Query::expr()->count('LID'),
            'STATES' => Query::expr()->countDistinct('ACTIVE'),
        ])
        ->fetch()
;

echo $row['LANGUAGES'] . ' ' . $row['STATES'];
```

На сайте с двумя активными языками код выведет `2 1`.

Оба языка активны, поэтому у поля `ACTIVE` одно значение.

## Смотрите также

- [Expression::count](count.md)
- [Query::setDistinct](../query/set-distinct.md)
