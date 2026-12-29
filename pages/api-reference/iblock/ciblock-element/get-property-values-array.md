---
title: Заполнить значения свойств по ссылке CIBlockElement::GetPropertyValuesArray
description: 'Метод CIBlockElement::GetPropertyValuesArray заполняет массив элементов значениями свойств по ссылке. Ключ результата — идентификатор элемента, без GET_RAW_DATA значения экранированы.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде значения свойств читают через ORM-класс `Element{ApiCode}Table` с кодами свойств в `setSelect()`. Для этого задайте инфоблоку символьный код API, а свойству — символьный код.

Классический метод нужен, если коды API и свойств задать нельзя.

{% endnote %}

Метод `CIBlockElement::GetPropertyValuesArray` записывает значения свойств в переданный массив по ссылке.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function GetPropertyValuesArray(&$result, $iblockID, $filter, $propertyFilter = array(), $options = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| result\* | `array` | Задает массив элементов по ссылке. Ключи — `ID` элементов |
| iblockID\* | `int` | Задает `ID` инфоблока |
| filter\* | `array` | Задает фильтр `GetList` для отбора элементов |
| propertyFilter | `array` | Задает отбор свойств ключами `ID` или `CODE` и `ACTIVE`. Без `ACTIVE` берутся только активные свойства |
| options | `array` | Задает опции `USE_PROPERTY_ID`, `GET_RAW_DATA`, `PROPERTY_FIELDS` |

Если передать и `ID`, и `CODE`, действует `ID`.

### Опции {#options}

| Опция | Описание |
| --- | --- |
| `USE_PROPERTY_ID` | Ключи значений — `ID` свойств вместо кодов. Включается значением `Y` |
| `GET_RAW_DATA` | Не экранирует значения и не добавляет ключи с префиксом `~`. Включается значением `Y` |
| `PROPERTY_FIELDS` | Список полей описания свойства, которые попадут в результат |

## Возвращаемое значение

Метод ничего не возвращает. Результат он записывает в параметр `result`.

Строка элемента — это запись самого элемента, а значения свойств лежат в ключе `PROPERTIES`. В значении свойства доступны ключи:

| Ключ | Описание |
| --- | --- |
| `VALUE` | Значение свойства |
| `DESCRIPTION` | Описание значения |
| `PROPERTY_VALUE_ID` | Идентификатор значения |
| `VALUE_ENUM` | Текст варианта списка |
| `VALUE_XML_ID` | Внешний код варианта списка |
| `VALUE_SORT` | Индекс сортировки варианта списка |

Остальные ключи — поля описания свойства, например `ID`, `CODE`, `NAME`, `PROPERTY_TYPE`, `MULTIPLE`.

## Особенности

-  Пустой массив `result` метод заполняет всеми элементами фильтра. Непустой — только элементами, чьи `ID` уже есть среди ключей.

-  Если у записи элемента есть ключ `PROPERTIES`, значения свойств ложатся в него. Если ключа нет, метод заменяет всю запись элемента.

-  Без опции `GET_RAW_DATA` значения в результате экранированы для HTML, а исходные лежат в ключах с префиксом `~`.

-  Если массив `result` не заполнился, проверьте, что ключи совпадают с `ID` элементов фильтра.

## Примеры

Пример заполняет массив с элементом `4` значениями свойств `ARTNUMBER` и `MATERIAL`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$elements = [
    4 => ['ID' => 4, 'NAME' => '', 'PROPERTIES' => []],
];

CIBlockElement::GetPropertyValuesArray(
    $elements,
    2,
    ['ID' => [4, 5]],
    ['ID' => [9, 11]]
);

foreach ($elements as $id => $element)
{
    echo 'Элемент ', $id, PHP_EOL;

    foreach ($element['PROPERTIES'] as $code => $property)
    {
        echo '  ', $code, ': ', var_export($property['VALUE'], true), PHP_EOL;
    }
}
```

Например:

```text
Элемент 4
  ARTNUMBER: '177-77-хх'
  MATERIAL: array (
  0 => 'трикотаж',
)
```

## Смотрите также

- [Прочитать значения свойств по фильтру](get-property-values.md)
- [Прочитать свойства многих элементов](../../../modules/iblocks/property-values.md#read-many-elements)
