---
title: Задать значение условия Condition::setValue
description: Метод Condition::setValue заменяет значение условия фильтра ORM. Метод не проверяет, подходит ли значение к оператору.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::setValue` заменяет значение условия. Поле и оператор остаются прежними. Метод нужен, чтобы подставить в готовый фильтр другое значение, например другой список для условия `IN`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function setValue($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение. Какие значения подходят для оператора — в разделе [Операторы и значения](index.md#operators) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает, поэтому вызовы нельзя объединить в цепочку.

## Особенности

- Метод не проверяет, подходит ли значение к оператору. Для операторов `in` и `between` передайте массив. Для `in` ядро превращает скалярное значение в список из одного элемента. Для `between` ядро не выбрасывает исключение, а строит неверный SQL.
- Для значения `null` с оператором `=` запрос строит в SQL `IS NULL`, с оператором `<>` или `!=` — `IS NOT NULL`.
- Чтобы сравнить поле с другим полем, передайте объект [ColumnExpression](../expressions/column-expression/index.md) с именем второго поля.

## Примеры

**Пример.** Код заменяет список языков в условии и выводит часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Query::filter()->whereIn('LID', ['en']);
$filter->getConditions()[0]->setValue(['en', 'ru']);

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
WHERE `main_localization_language`.`LID` IN ('en', 'ru')
```

## Смотрите также

- [Condition::getValue](get-value.md)
- [Condition::setOperator](set-operator.md)
