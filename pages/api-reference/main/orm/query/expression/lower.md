---
title: Создать поле в нижнем регистре Expression::lower
description: Метод Expression::lower создает поле ExpressionField с выражением LOWER(%s), которое переводит значение поля в нижний регистр.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::lower` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `LOWER(%s)`. Такое поле возвращает значение поля в нижнем регистре.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function lower($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя строкового поля сущности, например `NAME` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_LOWER`.

## Примеры

**Пример.** Код выбирает названия языков в нижнем регистре:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows =
    LanguageTable::query()
        ->setSelect(['LID', 'NAME_LOWER' => Query::expr()->lower('NAME')])
        ->setOrder(['LID' => 'ASC'])
        ->fetchAll()
;

foreach ($rows as $row)
{
    echo $row['LID'] . ' ' . $row['NAME_LOWER'] . "\n";
}
```

На сайте с языками `English` и `Russian` код выведет:

```text
en english
ru russian
```

## Смотрите также

- [Expression::upper](upper.md)
