---
title: Прочитать свойства элемента CIBlockElement::GetProperty
description: 'Метод CIBlockElement::GetProperty возвращает описание и значения свойств одного элемента. Для множественного свойства идет отдельная строка на каждое значение.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде читайте свойства через ORM-класс инфоблока `Element{ApiCode}Table`. Он получает поля и свойства одним запросом и сразу для нескольких элементов. Для этого задайте инфоблоку символьный код API, а каждому свойству — символьный код.

Как прочитать значения через ORM, описано в разделе [Прочитать свойства элемента](../../../modules/iblocks/property-values.md#read-element-properties).

Метод `GetProperty` нужен, если задать эти коды нельзя или вместе со значением требуется описание свойства.

{% endnote %}

Метод `CIBlockElement::GetProperty` возвращает свойства одного элемента. Для множественного свойства метод возвращает отдельную строку на каждое значение.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function GetProperty(
    $IBLOCK_ID,
    $ELEMENT_ID,
    $by = "sort",
    $order = "asc",
    $arFilter = Array()
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| IBLOCK_ID\* | `int` | Задает `ID` инфоблока |
| ELEMENT_ID\* | `int` | Задает `ID` элемента |
| by | `array`, `string` | Задает [сортировку](#order). Массив имеет вид `['поле' => 'направление']`. По умолчанию — `"sort"` |
| order | `array`, `string` | Задает [фильтр](#filter), если в `by` передан массив. Если в `by` передана строка, задает направление сортировки. По умолчанию — `"asc"` |
| arFilter | `array` | Задает [фильтр](#filter), если в `by` передана строка. По умолчанию — пустой массив |

### Поля сортировки {#order}

| Поле | Описание |
| --- | --- |
| `sort` | Сортирует по индексу сортировки свойства. Это же поле метод использует вместо неизвестного |
| `id` | Сортирует по `ID` свойства |
| `name` | Сортирует по названию свойства |
| `active` | Сортирует по активности свойства |
| `value_id` | Сортирует по `ID` значения |
| `enum_sort` | Сортирует по индексу сортировки варианта списка |

### Ключи фильтра {#filter}

Метод объединяет условия через И. Неизвестные ключи и пустые значения метод пропускает.

| Ключ | Описание |
| --- | --- |
| `ID` | Отбирает свойство по `ID`. Принимает число или массив чисел |
| `CODE` | Отбирает по символьному коду без учета регистра. Символы `%` и `_` работают как маска |
| `NAME` | Отбирает по названию без учета регистра. Символы `%` и `_` работают как маска |
| `ACTIVE` | Отбирает активные свойства — `Y` или неактивные — `N`. Без этого ключа метод возвращает и те и другие |
| `SEARCHABLE` | Отбирает свойства, которые участвуют в поиске, — `Y` или не участвуют — `N` |
| `PROPERTY_TYPE` | Отбирает по базовому типу, например `S`, `N`, `L`, `F`, `E`, `G` |
| `EMPTY` | Отбирает свойства по наличию значения. `N` — только заполненные, `Y` — только пустые |

## Возвращаемое значение

Метод возвращает объект `CIBlockPropertyResult`, наследник `CDBResult`. Строки читают методом `Fetch()` или `GetNext()`.

Метод `GetNext()` экранирует значения для HTML, а исходные сохраняет в ключах с префиксом `~`, например `~VALUE`.

Строка содержит поля описания свойства, например `ID`, `CODE`, `NAME`, `PROPERTY_TYPE`, `MULTIPLE`, и поля значения.

| Ключ | Описание |
| --- | --- |
| `PROPERTY_VALUE_ID` | Содержит идентификатор значения. Формат зависит от версии хранения свойств |
| `VALUE` | Содержит значение или `null`, если свойство не заполнено. Для списка это `ID` варианта, для файла — `ID` файла |
| `DESCRIPTION` | Содержит описание значения или `null` |
| `VALUE_ENUM` | Содержит текст варианта для свойства-списка |
| `VALUE_XML_ID` | Содержит внешний код варианта для свойства-списка |
| `VALUE_SORT` | Содержит индекс сортировки варианта для свойства-списка |

## Особенности

-  Незаполненное свойство возвращается строкой, в которой `VALUE` равно `null`. Чтобы пропустить такие свойства, передайте в фильтре `'EMPTY' => 'N'`.

-  Метод не проверяет, что элемент существует. Для несуществующего элемента он вернет все свойства инфоблока с пустыми значениями.

-  Права пользователя метод не проверяет. Как проверить право на чтение, описано в разделе [Проверить права пользователя](../../../modules/iblocks/elements.md#check-permissions).

-  В инфоблоке с версией хранения свойств 2 текст варианта списка метод берет из кеша. Пока кеш не обновился, `VALUE_ENUM` может быть пустым.

-  Каждый вызов выполняет запрос к базе данных. Не вызывайте метод в цикле по элементам. Как прочитать свойства многих элементов, описано в разделе [Прочитать свойства многих элементов](../../../modules/iblocks/property-values.md#read-many-elements).

-  Если в `by` передан массив, фильтр зависит от `order`. При `order`, не равном `asc`, фильтром становится четвертый аргумент. Если `order` равен `asc`, фильтром остается пятый аргумент, а массив из `by` задает только сортировку.

## Примеры

Пример читает одиночное свойство `ARTNUMBER`, все значения множественного свойства `MATERIAL` и считает заполненные значения свойства `COLOR`.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $result = CIBlockElement::GetProperty(2, 4, ['sort' => 'asc'], ['CODE' => 'ARTNUMBER']);
  $row = $result->Fetch();

  echo 'ARTNUMBER: ', $row['VALUE'], PHP_EOL;

  $result = CIBlockElement::GetProperty(2, 4, ['value_id' => 'asc'], [
      'CODE' => 'MATERIAL',
      'EMPTY' => 'N',
  ]);

  while ($row = $result->Fetch())
  {
      echo 'MATERIAL: ', $row['VALUE'], PHP_EOL;
  }

  $result = CIBlockElement::GetProperty(2, 4, ['sort' => 'asc'], ['CODE' => 'COLOR', 'EMPTY' => 'N']);

  echo 'Значений COLOR: ', $result->SelectedRowsCount(), PHP_EOL;
  ```

  Например:

  ```text
  ARTNUMBER: 177-77-хх
  MATERIAL: трикотаж
  Значений COLOR: 0
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\IblockTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $iblockId = 0;

  try
  {
      $iblock = new CIBlock();
      $iblockId = $iblock->Add([
          'IBLOCK_TYPE_ID' => 'news',
          'SITE_ID' => 's1',
          'CODE' => 'demo_read_prop',
          'API_CODE' => 'demoreadprop',
          'NAME' => 'Демонстрационный инфоблок',
          'WORKFLOW' => 'N',
      ]);

      $property = new CIBlockProperty();
      $property->Add(['IBLOCK_ID' => $iblockId, 'CODE' => 'ARTNUMBER', 'NAME' => 'Артикул', 'PROPERTY_TYPE' => 'S']);
      $property->Add(['IBLOCK_ID' => $iblockId, 'CODE' => 'MATERIAL', 'NAME' => 'Материал', 'PROPERTY_TYPE' => 'S', 'MULTIPLE' => 'Y']);

      $element = new CIBlockElement();
      $elementId = $element->Add([
          'IBLOCK_ID' => $iblockId,
          'NAME' => 'Зимняя коллекция',
          'PROPERTY_VALUES' => [
              'ARTNUMBER' => '177-77-хх',
              'MATERIAL' => ['трикотаж'],
          ],
      ]);

      $entity = IblockTable::compileEntity('demoreadprop');

      if (!$entity)
      {
          throw new RuntimeException('Инфоблок с кодом API demoreadprop не найден');
      }

      $elementClass = $entity->getDataClass();
      $item = $elementClass::getByPrimary($elementId, ['select' => ['ID', 'ARTNUMBER', 'MATERIAL']])->fetchObject();

      echo 'ARTNUMBER: ', $item->get('ARTNUMBER')?->getValue(), PHP_EOL;

      foreach ($item->get('MATERIAL') ?? [] as $value)
      {
          echo 'MATERIAL: ', $value->getValue(), PHP_EOL;
      }
  }
  finally
  {
      if ($iblockId)
      {
          CIBlock::Delete($iblockId);
      }
  }
  ```

  Пример читает только два свойства: `ARTNUMBER` и `MATERIAL`. Свойство `COLOR` во временном инфоблоке не создается.

  ```text
  ARTNUMBER: 177-77-хх
  MATERIAL: трикотаж
  ```

{% endlist %}

## Смотрите также

- [Прочитать значения свойств по фильтру](get-property-values.md)
- [Прочитать свойства элемента](../../../modules/iblocks/property-values.md#read-element-properties)
