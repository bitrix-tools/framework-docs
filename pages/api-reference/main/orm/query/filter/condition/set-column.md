---
title: Задать поле условия Condition::setColumn
description: Метод Condition::setColumn заменяет поле условия фильтра ORM. Оператор и значение условия не меняются.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::setColumn` заменяет поле условия. Оператор и значение остаются прежними. Метод нужен, чтобы перенести готовое условие на другое поле, например на поле связанного ORM-класса.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function setColumn($column)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| column\* | `string`, [`Bitrix\Main\ORM\Fields\Field`](../../../fields/field/index.md) или `null` | Задает поле — имя поля, цепочку через точку или объект поля. Допустимые значения описаны у параметра `column` [конструктора](construct.md) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает, поэтому вызовы нельзя объединить в цепочку.

## Особенности

- Метод не проверяет поле. Если у ORM-класса нет такого поля, запрос выбросит исключение `Bitrix\Main\SystemException`, когда начнет строить SQL.
- Метод [setDefinition](set-definition.md) делает то же самое — вызывает `setColumn` с тем же аргументом.

## Примеры

**Пример.** Код переносит условие фильтра с поля `LID` на поле `CODE` и выводит часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Query::filter()->where('LID', 'ru');
$filter->getConditions()[0]->setColumn('CODE');

$sql =
    LanguageTable::query()
        ->setSelect(['LID'])
        ->where($filter)
        ->getQuery()
;

echo strstr($sql, 'WHERE');
```

Код выведет:

```text
WHERE `main_localization_language`.`CODE` = 'ru'
```

## Смотрите также

- [Condition::getColumn](get-column.md)
- [Condition::setDefinition](set-definition.md)
