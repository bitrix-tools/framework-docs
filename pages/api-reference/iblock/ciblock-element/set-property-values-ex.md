---
title: Изменить переданные свойства CIBlockElement::SetPropertyValuesEx
description: 'Метод CIBlockElement::SetPropertyValuesEx меняет только переданные активные свойства элемента. Ничего не возвращает, пустой массив значение не очищает.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде значения свойств пишут через `set()` и `save()` объекта элемента, если проект не обрабатывает события этих методов. Для этого задайте инфоблоку символьный код API, а свойству — символьный код.

Классический метод нужен, если проект подписан на события `OnIBlockElementSetPropertyValuesEx` и `OnAfterIBlockElementSetPropertyValuesEx`.

Способы записи свойств сравнены в разделе [Записать значения с событиями классического API](../../../modules/iblocks/property-values.md#set-property-values-ex).

{% endnote %}

Метод `CIBlockElement::SetPropertyValuesEx` меняет значения переданных активных свойств элемента. Остальные свойства он не трогает.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function SetPropertyValuesEx($ELEMENT_ID, $IBLOCK_ID, $PROPERTY_VALUES, $FLAGS = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ELEMENT_ID\* | `int` | Задает `ID` элемента |
| IBLOCK_ID\* | `int` | Задает `ID` инфоблока. Значение `0` означает, что метод определит инфоблок сам |
| PROPERTY_VALUES\* | `array` | Задает значения свойств. Ключ — код или `ID` свойства |
| FLAGS | `array` | Задает флаги `NewElement` и `DoNotValidateLists` |

Флаг `NewElement` не читает текущие значения свойств из базы. Флаг `DoNotValidateLists` не проверяет, что вариант списка существует. Оба флага действуют при любом значении, даже `false`: метод проверяет наличие ключа.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Об ошибках метод не сообщает. Неизвестное свойство, `ELEMENT_ID` не больше нуля и не массив в `PROPERTY_VALUES` он молча пропускает. Молча пропущенная запись выглядит как успешная, поэтому проверяйте коды свойств и результат отдельным чтением.

-  Метод меняет только свойства из параметра `PROPERTY_VALUES`. Свойства, которых в массиве нет, остаются как были.

-  Пустой массив `[]` как значение свойство не очищает, а пропускается. Для очистки передайте `false`. Свойство типа «Файл» значение `false` не очищает: не массив метод пропускает, файл удаляют значением `['del' => 'Y']`.

-  Файл записывают только массивом `CFile::MakeFileArray()`. Числовой `ID` файла метод пропускает. Удаляют файлы значением `['del' => 'Y']`.

-  Для множественного свойства передают полный набор значений. Старые значения, которых нет в новом наборе, удаляются. Файлы прежнего набора метод тоже удаляет, этим он отличается от [Update](update.md): тот новые файлы добавляет к прежним.

-  Значение с описанием передают массивом с ключами `VALUE` и `DESCRIPTION`, и ключи должны идти именно в этом порядке: метод сравнивает первый и второй ключ. При обратном порядке текстом значения станет описание, а описание потеряется. Остальные форматы значений — в таблице [Значения свойств](add.md#property-values).

-  Неизвестный вариант списка метод отбрасывает, но старое значение к этому моменту уже удалено. Свойство-список становится пустым.

-  Метод не проверяет обязательность свойств и права пользователя. Дату изменения элемента, тегированный кеш, фасетный индекс и поиск он не обновляет.

## Примеры

Примеры записывают одно свойство, очищают его и пропускают неизвестный код свойства.

### Записать одно свойство

Пример меняет значение одного свойства, не трогая остальные. Модуль `iblock` уже подключен, в переменных `$elementId` и `$iblockId` лежат `ID` элемента и инфоблока, в инфоблоке есть свойство `AUTHOR`.

```php
CIBlockElement::SetPropertyValuesEx($elementId, $iblockId, [
    'AUTHOR' => 'Пресс-служба',
]);
```

Метод ничего не возвращает и об ошибках не сообщает. Результат проверяют чтением свойства.

### Очистить свойство и пропустить неизвестное

Пример записывает значение свойства, затем передает пустой массив и `false`, чтобы показать разницу.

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
          'CODE' => 'demo_props_ex',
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
          'NAME' => 'Новость про коллекцию',
      ]);

      CIBlockElement::SetPropertyValuesEx($elementId, $iblockId, [
          'SOURCE' => 'Пресс-служба',
      ]);

      CIBlockElement::SetPropertyValuesEx($elementId, $iblockId, [
          'SOURCE' => [],
      ]);

      $result = CIBlockElement::GetProperty($iblockId, $elementId, ['sort' => 'asc'], ['CODE' => 'SOURCE']);
      echo 'После пустого массива: ', var_export($result->Fetch()['VALUE'], true), PHP_EOL;

      CIBlockElement::SetPropertyValuesEx($elementId, $iblockId, [
          'SOURCE' => false,
      ]);

      $result = CIBlockElement::GetProperty($iblockId, $elementId, ['sort' => 'asc'], ['CODE' => 'SOURCE']);
      echo 'После false: ', var_export($result->Fetch()['VALUE'], true), PHP_EOL;

      CIBlockElement::SetPropertyValuesEx($elementId, $iblockId, ['UNKNOWN_CODE' => 'value']);
      echo 'Неизвестное свойство пропущено', PHP_EOL;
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
  После пустого массива: 'Пресс-служба'
  После false: NULL
  Неизвестное свойство пропущено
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
          'CODE' => 'demo_props_ex',
          'API_CODE' => 'demoprops',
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
          'NAME' => 'Новость про коллекцию',
      ]);

      $entity = IblockTable::compileEntity('demoprops');

      if (!$entity)
      {
          throw new RuntimeException('Инфоблок с кодом API demoprops не найден');
      }

      $elementClass = $entity->getDataClass();

      $item = $elementClass::getByPrimary($elementId, ['select' => ['ID', 'SOURCE']])->fetchObject();
      $item->set('SOURCE', 'Пресс-служба');
      $item->save();

      $item = $elementClass::getByPrimary($elementId, ['select' => ['ID', 'SOURCE']])->fetchObject();
      echo 'После записи: ', var_export($item->get('SOURCE')?->getValue(), true), PHP_EOL;

      $item->set('SOURCE', null);
      $item->save();

      $item = $elementClass::getByPrimary($elementId, ['select' => ['ID', 'SOURCE']])->fetchObject();
      echo 'После очистки: ', var_export($item->get('SOURCE')?->getValue(), true), PHP_EOL;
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
  После записи: 'Пресс-служба'
  После очистки: ''
  ```

  Очистка через ORM передает `null` в значение свойства. Пустой массив, как в классическом API, здесь не используется.

{% endlist %}

## Смотрите также

- [Заменить все значения свойств](set-property-values.md)
- [Обновить кеш и индексы](../../../modules/iblocks/property-values.md#refresh-cache-and-indexes)
