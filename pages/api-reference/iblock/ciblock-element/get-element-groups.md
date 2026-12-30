---
title: Получить разделы элемента CIBlockElement::GetElementGroups
description: 'Метод CIBlockElement::GetElementGroups возвращает разделы элемента, в том числе привязки через свойства типа Привязка к разделам. Права и активность не проверяет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде привязки элемента к разделам читают через [SectionElementTable](../section-element-table/index.md) со связью `IBLOCK_SECTION`. Добавьте в условие `ADDITIONAL_PROPERTY_ID = null`, чтобы исключить привязки через свойства. Адрес раздела ORM не формирует.

Классический метод нужен, если вместе с разделами требуется адрес раздела.

{% endnote %}

Метод `CIBlockElement::GetElementGroups` возвращает разделы, к которым привязан элемент.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function GetElementGroups($ID, $bElementOnly = false, $arSelect = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int`, `array` | Задает `ID` элемента или массив идентификаторов |
| bElementOnly | `bool` | Задает отбор только привязок к разделам. `false` добавляет привязки через свойства типа «Привязка к разделам» |
| arSelect | `array` | Задает поля выборки из [таблицы полей](#select). По умолчанию — пустой массив, тогда метод выбирает все поля раздела |

### Поля выборки {#select}

| Поле | Описание |
| --- | --- |
| `ID`, `NAME`, `CODE`, `XML_ID`, `EXTERNAL_ID`, `TMP_ID` | Идентификаторы, название и символьный код раздела |
| `ACTIVE`, `GLOBAL_ACTIVE`, `SORT` | Активность, активность с учетом родителей, сортировка |
| `IBLOCK_ID`, `IBLOCK_SECTION_ID` | Инфоблок и родительский раздел |
| `TIMESTAMP_X`, `DATE_CREATE`, `CREATED_BY`, `MODIFIED_BY` | Даты и авторы |
| `PICTURE`, `DETAIL_PICTURE`, `DESCRIPTION`, `DESCRIPTION_TYPE` | Картинки и описание |
| `LEFT_MARGIN`, `RIGHT_MARGIN`, `DEPTH_LEVEL` | Положение раздела в дереве |
| `SEARCHABLE_CONTENT`, `SOCNET_GROUP_ID` | Поисковое содержимое и группа соцсети |
| `LIST_PAGE_URL`, `SECTION_PAGE_URL` | Шаблоны адресов списка и раздела |
| `IBLOCK_TYPE_ID`, `IBLOCK_CODE`, `IBLOCK_EXTERNAL_ID` | Тип, код и внешний код инфоблока |
| `IBLOCK_ELEMENT_ID`, `ADDITIONAL_PROPERTY_ID` | Элемент и свойство, через которое сделана привязка |

## Возвращаемое значение

Метод возвращает объект `CIBlockResult` со строками разделов.

## Особенности

-  Без параметра `bElementOnly` метод возвращает и привязки через свойства типа «Привязка к разделам». Каждая такая привязка идет отдельной строкой.

-  Права пользователя и активность элемента метод не проверяет.

-  Порядок строк не задан. Сортируйте результат сами, если порядок важен.

-  Для массива элементов добавьте `IBLOCK_ELEMENT_ID` в выборку, иначе не определить, к какому элементу относится строка.

-  Если в `arSelect` нет ни одного известного поля, метод заканчивается исключением `SqlQueryException`. Передавайте имена из [таблицы полей](#select) или пустой массив.

-  Адрес раздела собирает `GetNext()`. Метод `Fetch()` возвращает шаблон `#SITE_DIR#/catalog/#SECTION_CODE#/`.

## Примеры

Пример читает разделы элемента `4` и сравнивает классический API с ORM.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $result = CIBlockElement::GetElementGroups(4, true, ['ID', 'NAME', 'CODE']);

  while ($section = $result->Fetch())
  {
      echo $section['ID'], ' | ', $section['NAME'], ' | ', $section['CODE'], PHP_EOL;
  }

  $result = CIBlockElement::GetElementGroups(4, false, ['ID', 'IBLOCK_ELEMENT_ID']);

  echo 'Разделов: ', $result->SelectedRowsCount(), PHP_EOL;
  ```

  Например:

  ```text
  8 | Штаны | pants
  Разделов: 1
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\SectionElementTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $rows = SectionElementTable::getList([
      'select' => ['IBLOCK_SECTION_ID', 'SECTION_NAME' => 'IBLOCK_SECTION.NAME', 'SECTION_CODE' => 'IBLOCK_SECTION.CODE'],
      'filter' => ['=IBLOCK_ELEMENT_ID' => 4, '=ADDITIONAL_PROPERTY_ID' => null],
  ])->fetchAll();

  foreach ($rows as $row)
  {
      echo $row['IBLOCK_SECTION_ID'], ' | ', $row['SECTION_NAME'], ' | ', $row['SECTION_CODE'], PHP_EOL;
  }
  ```

  Условие `ADDITIONAL_PROPERTY_ID` равное `null` оставляет только привязки к разделам инфоблока. Например:

  ```text
  8 | Штаны | pants
  ```

{% endlist %}

## Смотрите также

- [Получить все разделы элемента](../../../modules/iblocks/elements.md#get-element-sections)
- [Заменить разделы элемента](set-element-section.md)
