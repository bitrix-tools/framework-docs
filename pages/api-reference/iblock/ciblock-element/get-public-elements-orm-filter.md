---
title: Дополнить ORM-фильтр опубликованных элементов CIBlockElement::getPublicElementsOrmFilter
description: 'Метод CIBlockElement::getPublicElementsOrmFilter добавляет в ORM-фильтр условия, которые исключают копии документооборота и оставляют опубликованные элементы.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::getPublicElementsOrmFilter` дополняет переданный ORM-фильтр условиями, которые отбирают опубликованные элементы и исключают сами копии документооборота.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function getPublicElementsOrmFilter(array $filter): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `array` | Задает исходный ORM-фильтр. Метод возвращает его же с добавленными условиями |

## Возвращаемое значение

Метод возвращает массив фильтра с двумя добавленными условиями.

| Ключ | Значение | Смысл |
| --- | --- | --- |
| `=WF_STATUS_ID` | `1` | Отбирает опубликованные элементы |
| `==WF_PARENT_ELEMENT_ID` | `null` | Исключает копии документооборота |

## Особенности

-  Метод перезаписывает только ключи `=WF_STATUS_ID` и `==WF_PARENT_ELEMENT_ID`. Условие с другим префиксом, например `!=WF_STATUS_ID`, остается в фильтре.

-  Активность элемента и даты активности метод не проверяет. Отбор по `ACTIVE` и `ACTIVE_FROM` добавляйте в фильтр сами.

-  Для `GetList` этот фильтр не нужен: метод сам отбирает опубликованные элементы, а ключ `'SHOW_HISTORY' => 'Y'` этот отбор отключает.

## Примеры

Пример строит фильтр для инфоблока `1` и считает по нему опубликованные элементы.

```php
<?php
use Bitrix\Iblock\ElementTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$filter = CIBlockElement::getPublicElementsOrmFilter([
    '=IBLOCK_ID' => 1,
]);

echo 'Ключи фильтра: ', implode(', ', array_keys($filter)), PHP_EOL;

$row = ElementTable::getList([
    'select' => ['CNT'],
    'filter' => $filter,
    'runtime' => [
        new \Bitrix\Main\Entity\ExpressionField('CNT', 'COUNT(*)'),
    ],
])->fetch();

echo 'Опубликовано: ', $row['CNT'], PHP_EOL;
```

Например:

```text
Ключи фильтра: =IBLOCK_ID, =WF_STATUS_ID, ==WF_PARENT_ELEMENT_ID
Опубликовано: 3
```

## Смотрите также

- [Получить список элементов](get-list.md)
- [Учесть, что отбирает ORM-запрос](../../../modules/iblocks/elements.md#orm-query-scope)
