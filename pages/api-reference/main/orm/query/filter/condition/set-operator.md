---
title: Задать оператор условия Condition::setOperator
description: Метод Condition::setOperator заменяет оператор условия фильтра ORM. Метод не проверяет оператор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::setOperator` заменяет оператор условия. Поле и значение остаются прежними. Метод нужен, чтобы изменить сравнение в готовом фильтре, например заменить `=` на `<>`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function setOperator($operator)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| operator\* | `string` | Задает оператор, например `<>` или `in`. Список операторов — в разделе [Операторы и значения](index.md#operators) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает, поэтому вызовы нельзя объединить в цепочку.

## Особенности

- Метод не проверяет оператор. Если оператор неизвестен или записан в верхнем регистре, например `'IN'`, запрос завершится ошибкой, когда начнет строить SQL.
- Метод не меняет значение. Если меняете оператор на `in` или `between`, задайте подходящее значение методом [setValue](set-value.md). Для `between` значение — массив из двух границ. Если передать строку, ядро не выбрасывает исключение, а строит неверный SQL.

## Примеры

**Пример.** Код меняет оператор и значение условия и выводит часть SQL с условием. Код не выполняет запрос:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Query::filter()->where('SORT', 100);

$condition = $filter->getConditions()[0];
$condition->setOperator('between');
$condition->setValue([1, 10]);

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
WHERE `main_localization_language`.`SORT` BETWEEN 1 AND 10
```

## Смотрите также

- [Condition::getOperator](get-operator.md)
- [Condition::setValue](set-value.md)
