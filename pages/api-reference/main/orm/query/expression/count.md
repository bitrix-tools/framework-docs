---
title: Создать поле с количеством значений Expression::count
description: Метод Expression::count создает поле ExpressionField с выражением COUNT(%s) по указанному полю или COUNT(*), если передать звездочку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::count` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с агрегатной функцией `COUNT`. Для имени поля метод создает выражение `COUNT(%s)`, для строки `*` — выражение `COUNT(*)` без полей.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function count($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя поля сущности, например `ID` или `CULTURE.NAME`. Для строки `*` метод создает выражение `COUNT(*)` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_COUNT`.

## Примеры

**Пример.** Код создает поля для двух видов подсчета и считает языки сайта:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$byField = Query::expr()->count('LID');
$allRows = Query::expr()->count('*');

echo $byField->getExpression() . ' ' . $allRows->getExpression() . "\n";

$row = LanguageTable::query()->setSelect(['CNT' => $allRows])->fetch();

echo $row['CNT'];
```

На сайте с двумя языками код выведет:

```text
COUNT(%s) COUNT(*)
2
```

## Смотрите также

- [Expression::countDistinct](count-distinct.md)
- [DataManager::getCount](../../data/data-manager/get-count.md)
- [Query::expr](../query/expr.md)
