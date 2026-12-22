---
title: Создать поле в верхнем регистре Expression::upper
description: Метод Expression::upper создает поле ExpressionField с выражением UPPER(%s), которое переводит значение поля в верхний регистр.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::upper` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с выражением `UPPER(%s)`. Такое поле возвращает значение поля в верхнем регистре.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function upper($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя строкового поля сущности, например `LID` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_UPPER`.

## Примеры

**Пример.** Код регистрирует поле в параметре `runtime` и выбирает его по имени, которое задал аргумент `Query::expr`:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows = LanguageTable::getList([
    'select' => ['LID', 'LID_UPPER'],
    'runtime' => [Query::expr('LID_UPPER')->upper('LID')],
    'order' => ['LID' => 'ASC'],
])->fetchAll();

foreach ($rows as $row)
{
    echo $row['LID'] . ' ' . $row['LID_UPPER'] . "\n";
}
```

На сайте с языками `en` и `ru` код выведет:

```text
en EN
ru RU
```

## Смотрите также

- [Expression::lower](lower.md)
- [Query::registerRuntimeField](../query/register-runtime-field.md)
