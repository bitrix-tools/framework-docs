---
title: Посчитать разделы CIBlockSection::GetCount
description: 'Метод CIBlockSection::GetCount возвращает число разделов по фильтру. Ключи фильтра и проверка прав совпадают с GetList, свойства и пользовательские поля не поддерживаются.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

Для нового кода подходит подсчет строк в `Section{ID}Table`. Класс получают методом `Model\Section::compileEntityByIblock()`, как описано в разделе [Получить ORM-класс разделов](../../../modules/iblocks/sections.md#get-orm-class). ORM не проверяет права.

Метод `GetCount` нужен, когда число считается с учетом прав текущего пользователя.

{% endnote %}

Метод `CIBlockSection::GetCount` возвращает число разделов, которые подходят под фильтр.

Сигнатура метода в классе `CIBlockSection`:

```php
public static function GetCount($arFilter = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arFilter | `array` | Задает фильтр. Ключи совпадают с [ключами фильтра GetList](get-list.md#filter) |

## Возвращаемое значение

Метод возвращает целое число. Если разделов нет, возвращает `0`.

## Особенности

- Права пользователя метод проверяет по умолчанию, как [GetList](get-list.md). Отключает проверку ключ `'CHECK_PERMISSIONS' => 'N'`, порог задает `MIN_PERMISSION`, пользователя — `PERMISSIONS_BY`.

- Метод не поддерживает ключ `PROPERTY` и поля `UF_*`. Условия по свойствам и пользовательским полям в подсчет не попадают.

- Ловушки фильтра те же, что у [GetList](get-list.md). Пустое значение и неизвестный ключ снимают условие, кроме ключей `SECTION_ID`, `HAS_ELEMENT` и `RIGHT_MARGIN`: с пустым `SECTION_ID` метод считает разделы верхнего уровня, с пустым `HAS_ELEMENT` или `RIGHT_MARGIN` возвращает `0`. Ключ `SITE_ID` снимает условия по инфоблоку и тогда, когда под сайт вместе с `IBLOCK_CODE` и другими условиями не подошел ни один инфоблок, поэтому вместе с сайтом пропадают `IBLOCK_TYPE`, `IBLOCK_CODE` и подобные ключи.

- Метод считает только строки разделов. Число элементов инфоблока он не возвращает, для этого используют [GetSectionElementsCount](get-section-elements-count.md).

## Примеры

Пример считает все разделы инфоблока `2` и отдельно активные разделы. У инфоблока `1` разделов нет.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  echo 'Разделов в инфоблоке 2: ', CIBlockSection::GetCount(['IBLOCK_ID' => 2]), PHP_EOL;
  echo 'Разделов в инфоблоке 1: ', CIBlockSection::GetCount(['IBLOCK_ID' => 1]), PHP_EOL;
  echo 'Активных разделов в инфоблоке 2: ', CIBlockSection::GetCount(['IBLOCK_ID' => 2, 'ACTIVE' => 'Y']), PHP_EOL;
  ```

- D7

  Тот же подсчет через ORM. Условие по инфоблоку добавляет сам класс раздела.

  ```php
  <?php
  use Bitrix\Iblock\Model\Section;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $sectionClass = Section::compileEntityByIblock(2);
  $emptyIblockClass = Section::compileEntityByIblock(1);

  echo 'Разделов в инфоблоке 2: ', $sectionClass::getCount([]), PHP_EOL;
  echo 'Разделов в инфоблоке 1: ', $emptyIblockClass::getCount([]), PHP_EOL;
  echo 'Активных разделов в инфоблоке 2: ', $sectionClass::getCount(['ACTIVE' => 'Y']), PHP_EOL;
  ```

{% endlist %}

Например:

```text
Разделов в инфоблоке 2: 15
Разделов в инфоблоке 1: 0
Активных разделов в инфоблоке 2: 15
```

## Смотрите также

- [Получить список разделов](get-list.md)
- [Посчитать элементы раздела](get-section-elements-count.md)
