---
title: Записать значение свойства по коду CIBlockElement::SetPropertyValueCode
description: 'Метод CIBlockElement::SetPropertyValueCode записывает значение одного свойства по коду. Для несуществующего элемента возвращает false, неизвестный код не считает ошибкой.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде значение свойства пишут через `set()` и `save()` объекта элемента, если проект не обрабатывает события этого метода. Для этого задайте инфоблоку символьный код API, а свойству — символьный код.

Классический метод нужен, если проект подписан на события `OnIBlockElementSetPropertyValues` и `OnAfterIBlockElementSetPropertyValues`.

{% endnote %}

Метод `CIBlockElement::SetPropertyValueCode` записывает значение одного свойства по коду. Внутри он вызывает [SetPropertyValues](set-property-values.md) с кодом свойства.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function SetPropertyValueCode($ELEMENT_ID, $PROPERTY_CODE, $PROPERTY_VALUE)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ELEMENT_ID\* | `int` | Задает `ID` элемента |
| PROPERTY_CODE\* | `string`, `int` | Задает символьный код или `ID` свойства |
| PROPERTY_VALUE\* | `mixed` | Задает значение свойства |

## Возвращаемое значение

Метод возвращает `false`, если элемента нет. В остальных случаях возвращает `true`, в том числе при неизвестном коде свойства.

## Особенности

-  Неизвестный код свойства метод не считает ошибкой. Значение просто не записывается, а метод возвращает `true`.

-  В параметре `PROPERTY_VALUE` передают само значение, а не массив «код — значение».

-  Метод меняет одно свойство и не удаляет значения других свойств.

-  Метод не проверяет обязательность свойства и права пользователя. Дату изменения элемента, кеш, фасетный индекс и поиск он не обновляет.

## Примеры

Пример записывает значение свойства `SOURCE`, затем повторяет вызов для несуществующего элемента и для неизвестного кода.

{% list tabs %}

- Классический API

  ```php
  <?php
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
          'CODE' => 'demo_prop_code',
          'NAME' => 'Демонстрационный инфоблок',
          'WORKFLOW' => 'N',
      ]);

      if (!$iblockId)
      {
          throw new RuntimeException($iblock->getLastError());
      }

      $property = new CIBlockProperty();
      $property->Add([
          'IBLOCK_ID' => $iblockId,
          'CODE' => 'SOURCE',
          'NAME' => 'Источник',
          'PROPERTY_TYPE' => 'S',
      ]);

      $element = new CIBlockElement();
      $elementId = $element->Add([
          'IBLOCK_ID' => $iblockId,
          'NAME' => 'Зимняя коллекция',
      ]);

      echo 'Записано: ', var_export(CIBlockElement::SetPropertyValueCode($elementId, 'SOURCE', 'Пресс-служба'), true), PHP_EOL;

      $result = CIBlockElement::GetProperty($iblockId, $elementId, ['sort' => 'asc'], ['CODE' => 'SOURCE']);
      echo 'SOURCE: ', var_export($result->Fetch()['VALUE'], true), PHP_EOL;

      echo 'Несуществующий элемент: ', var_export(CIBlockElement::SetPropertyValueCode(999999999, 'SOURCE', 'x'), true), PHP_EOL;
      echo 'Неизвестный код: ', var_export(CIBlockElement::SetPropertyValueCode($elementId, 'UNKNOWN', 'x'), true), PHP_EOL;
  }
  finally
  {
      if ($iblockId)
      {
          CIBlock::Delete($iblockId);
      }
  }
  ```

  Код выведет:

  ```text
  Записано: true
  SOURCE: 'Пресс-служба'
  Несуществующий элемент: false
  Неизвестный код: true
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
          'CODE' => 'demo_prop_code',
          'API_CODE' => 'demopropcode',
          'NAME' => 'Демонстрационный инфоблок',
          'WORKFLOW' => 'N',
      ]);

      $property = new CIBlockProperty();
      $property->Add([
          'IBLOCK_ID' => $iblockId,
          'CODE' => 'SOURCE',
          'NAME' => 'Источник',
          'PROPERTY_TYPE' => 'S',
      ]);

      $element = new CIBlockElement();
      $elementId = $element->Add([
          'IBLOCK_ID' => $iblockId,
          'NAME' => 'Зимняя коллекция',
      ]);

      $entity = IblockTable::compileEntity('demopropcode');

      if (!$entity)
      {
          throw new RuntimeException('Инфоблок с кодом API demopropcode не найден');
      }

      $elementClass = $entity->getDataClass();

      $item = $elementClass::getByPrimary($elementId, ['select' => ['ID', 'SOURCE']])->fetchObject();
      $save = $item->set('SOURCE', 'Пресс-служба')->save();
      echo 'Записано: ', var_export($save->isSuccess(), true), PHP_EOL;

      $item = $elementClass::getByPrimary($elementId, ['select' => ['ID', 'SOURCE']])->fetchObject();
      echo 'SOURCE: ', var_export($item->get('SOURCE')?->getValue(), true), PHP_EOL;
  }
  finally
  {
      if ($iblockId)
      {
          CIBlock::Delete($iblockId);
      }
  }
  ```

  Код выведет:

  ```text
  Записано: true
  SOURCE: 'Пресс-служба'
  ```

{% endlist %}

## Смотрите также

- [Заменить все значения свойств](set-property-values.md)
- [Изменить переданные свойства](set-property-values-ex.md)
