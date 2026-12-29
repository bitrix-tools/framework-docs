---
title: Построить подзапрос по привязке CIBlockElement::SubQuery
description: 'Метод CIBlockElement::SubQuery строит подзапрос для фильтра GetList по идентификатору или свойству типа Привязка к элементам. Для свойства нужен инфоблок в фильтре, иначе метод возвращает null.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде подзапрос по привязке строят методом `whereIn()` с ORM-запросом, если сама выборка тоже идет через ORM. Пример есть в разделе [Использовать подзапрос](../../../modules/iblocks/element-queries.md#subquery).

Метод `SubQuery` нужен, если выборка остается на `GetList` и условие задается свойством типа «Привязка к элементам».

{% endnote %}

Метод `CIBlockElement::SubQuery` возвращает объект, который подставляется в фильтр [GetList](get-list.md) как значение ключа `ID`.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function SubQuery($strField, $arFilter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| strField\* | `string` | Задает поле подзапроса. Принимает `ID` или `PROPERTY_<код>` свойства типа «Привязка к элементам» |
| arFilter\* | `array` | Задает фильтр `GetList` для подзапроса |

## Возвращаемое значение

Метод возвращает объект `CIBlockElement` или `null`.

| Результат | Когда возвращается |
| --- | --- |
| Объект `CIBlockElement` | Поле `ID` или свойство типа «Привязка к элементам» с инфоблоком в фильтре |
| `null` | Поле не `ID`, свойство не найдено или не того типа, а для свойства в фильтре нет инфоблока |

## Особенности

-  Для поля `ID` инфоблок в фильтре не нужен. Для свойства `PROPERTY_<код>` в фильтре обязателен `IBLOCK_ID` или `=IBLOCK_ID`. Без него метод возвращает `null`, потому что не может найти описание свойства.

-  Свойство должно иметь тип «Привязка к элементам». Свойство другого типа метод не принимает.

-  Проверяйте результат на `null` до подстановки в фильтр. Значение `null` в ключе `ID` снимает условие, и `GetList` вернет все элементы инфоблока.

## Примеры

Пример отбирает товары, у которых есть активное торговое предложение: подзапрос строится по свойству `CML2_LINK` типа «Привязка к элементам».

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$subQuery = CIBlockElement::SubQuery('PROPERTY_CML2_LINK', [
    'IBLOCK_ID' => 3,
    'ACTIVE' => 'Y',
]);

$countIn = CIBlockElement::GetList([], ['IBLOCK_ID' => 2, 'ID' => $subQuery], true);
echo 'С условием IN: ', (int)$countIn, PHP_EOL;

$countNotIn = CIBlockElement::GetList([], ['IBLOCK_ID' => 2, '!ID' => $subQuery], true);
echo 'С условием NOT IN: ', (int)$countNotIn, PHP_EOL;

$nullable = CIBlockElement::SubQuery('PROPERTY_ARTNUMBER', ['ID' => 4]);
var_dump($nullable);

$wrongField = CIBlockElement::SubQuery('NAME', ['IBLOCK_ID' => 2]);
var_dump($wrongField);
```

Например:

```text
С условием IN: 38
С условием NOT IN: 1
NULL
NULL
```

## Смотрите также

- [Получить список элементов](get-list.md)
- [Использовать подзапрос](../../../modules/iblocks/element-queries.md#subquery)
