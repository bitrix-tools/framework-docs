---
title: Прочитать значения свойств по фильтру CIBlockElement::GetPropertyValues
description: 'Метод CIBlockElement::GetPropertyValues возвращает значения свойств для элементов по фильтру GetList. Ключи строки — идентификаторы свойств, права не проверяет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде значения свойств многих элементов читают через ORM-класс `Element{ApiCode}Table` с кодами свойств в `setSelect()`. Для этого задайте инфоблоку символьный код API, а свойству — символьный код.

Классический метод нужен, если коды API и свойств задать нельзя.

{% endnote %}

Метод `CIBlockElement::GetPropertyValues` возвращает значения свойств для элементов, которые отбирает фильтр [GetList](get-list.md).

Сигнатура метода в классе `CIBlockElement`:

```php
public static function GetPropertyValues($IBLOCK_ID, $arElementFilter, $extMode = false, $propertyFilter = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| IBLOCK_ID\* | `int` | Задает `ID` инфоблока. Метод всегда берет это значение, а `IBLOCK_ID` из фильтра игнорирует |
| arElementFilter\* | `array` | Задает фильтр `GetList` для отбора элементов |
| extMode | `bool` | Задает расширенный режим. `true` добавляет в строку `PROPERTY_VALUE_ID` и `DESCRIPTION` — массивы, где ключ — `ID` свойства |
| propertyFilter | `array` | Задает отбор свойств. Понимает только ключ `ID` со списком идентификаторов свойств |

## Возвращаемое значение

Метод возвращает объект результата, в котором на каждый элемент приходится одна строка.

| Ключ строки | Описание |
| --- | --- |
| `IBLOCK_ELEMENT_ID` | Содержит `ID` элемента |
| `<ID свойства>` | Содержит значение свойства или массив значений для множественного свойства |

## Особенности

-  Метод возвращает `ID` варианта для свойства-списка, а не текст. Текст получают методом [GetProperty](get-property.md) или по варианту списка.

-  Права пользователя метод не проверяет.

-  Элемент без значений свойств тоже дает строку: в ней будут только `IBLOCK_ELEMENT_ID` и ключи расширенного режима.

## Примеры

Пример читает значения свойств `ARTNUMBER` и `MATERIAL` элемента `4`.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $result = CIBlockElement::GetPropertyValues(
      2,
      ['ID' => 4],
      false,
      ['ID' => [9, 11]]
  );

  while ($row = $result->Fetch())
  {
      echo 'Элемент: ', $row['IBLOCK_ELEMENT_ID'], PHP_EOL;
      echo '  ARTNUMBER: ', var_export($row[9], true), PHP_EOL;
      echo '  MATERIAL: ', var_export($row[11], true), PHP_EOL;
  }
  ```

  Например:

  ```text
  Элемент: 4
    ARTNUMBER: '177-77-хх'
    MATERIAL: array (
    0 => 'трикотаж',
  )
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
          'CODE' => 'demo_read_values',
          'API_CODE' => 'demoreadvalues',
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

      $entity = IblockTable::compileEntity('demoreadvalues');

      if (!$entity)
      {
          throw new RuntimeException('Инфоблок с кодом API demoreadvalues не найден');
      }

      $elementClass = $entity->getDataClass();

      $result = $elementClass::getList([
          'select' => ['ID', 'ARTNUMBER', 'MATERIAL'],
          'filter' => ['=ID' => $elementId],
      ]);

      while ($item = $result->fetchObject())
      {
          echo '  ARTNUMBER: ', var_export($item->get('ARTNUMBER')?->getValue(), true), PHP_EOL;

          $materials = [];

          foreach ($item->get('MATERIAL') ?? [] as $value)
          {
              $materials[] = $value->getValue();
          }

          echo '  MATERIAL: ', var_export($materials, true), PHP_EOL;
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

  Значения свойств читают через `fetchObject()`. Обычный `fetch()` отдает их под длинными именами вида `IBLOCK_ELEMENTS_ELEMENT_<КОД>_<СВОЙСТВО>_VALUE`, поэтому ключа `ARTNUMBER` в строке нет.

  Например:

  ```text
    ARTNUMBER: '177-77-хх'
    MATERIAL: array (
    0 => 'трикотаж',
  )
  ```

  Инфоблок временный, поэтому `ID` элемента в этом примере другой. Значения свойств совпадают с классическим примером.

{% endlist %}

## Смотрите также

- [Прочитать свойства элемента](get-property.md)
- [Заполнить значения свойств по ссылке](get-property-values-array.md)
