---
title: Посчитать элементы раздела CIBlockSection::GetSectionElementsCount
description: 'Метод CIBlockSection::GetSectionElementsCount возвращает число элементов раздела вместе с подразделами. Права не проверяет, активные элементы считает только по ключу CNT_ACTIVE.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

Для нового кода подсчет строят через `Element{ApiCode}Table`. Задайте инфоблоку символьный код API, тогда класс элементов получают методом `IblockTable::compileEntity()`, как описано в разделе [Получить ORM-класс элементов](../../../modules/iblocks/property-values.md#get-orm-class). Поддерево раздела в таком запросе задают условием по границам дерева через связь `SECTIONS`, как описано в разделе [Посчитать элементы раздела](../../../modules/iblocks/sections.md#count-elements).

Метод `GetSectionElementsCount` нужен, когда код работает с классическим API и число нужно получить одним вызовом.

{% endnote %}

Метод `CIBlockSection::GetSectionElementsCount` возвращает число элементов раздела вместе с элементами подразделов. Права пользователя не проверяет.

Сигнатура метода в классе `CIBlockSection`:

```php
public static function GetSectionElementsCount(
    $ID,
    $arFilter = []
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор раздела |
| arFilter | `array` | Задает уточнения подсчета. Поддерживает ключи `CNT_ACTIVE`, `CNT_ALL` и `PROPERTY` |

### Ключи фильтра {#filter}

#|
|| **Ключ** | **Описание** ||
|| `CNT_ACTIVE` | Значение `Y` считает только активные элементы с подходящими датами активности. Без ключа метод считает и неактивные элементы ||
|| `CNT_ALL` | Значение `Y` добавляет к подсчету новые элементы документооборота, которые еще не опубликованы ||
|| `PROPERTY` | Задает условия по значениям свойств. Свойство ищется по коду во всех инфоблоках, поэтому передайте `IBLOCK_ID` или `IBLOCK_CODE`, иначе метод может найти свойство с тем же кодом в чужом инфоблоке ||
|#

## Возвращаемое значение

Метод возвращает целое число. Для несуществующего раздела и для раздела без элементов возвращает `0`.

## Особенности

- Метод не проверяет права пользователя. Он вернет число и для раздела, закрытого от текущего пользователя.

- Подразделы входят в подсчет всегда. Отключить их нельзя.

- Без ключей фильтра метод считает только опубликованные элементы. Условие запроса оставляет элементы с признаком опубликованной версии и без родительской версии документа. Новые версии документооборота в число не входят.

- Ключ `CNT_ALL` расширяет подсчет на новые элементы документооборота, которые еще не опубликованы. Ключ `CNT_ACTIVE` добавляет условие по активности и датам активности.

- Условия по свойствам метод строит по таблицам свойств инфоблока. Без `IBLOCK_ID` или `IBLOCK_CODE` в фильтре свойство ищется по коду во всех инфоблоках: условие сработает, но может найтись свойство с тем же кодом в чужом инфоблоке.

- Метод не учитывает признак `GLOBAL_ACTIVE` у подразделов. [GetList](get-list.md) при `bIncCnt` и подсчете с подразделами берет только подразделы с `GLOBAL_ACTIVE = Y`, поэтому числа могут различаться.

## Примеры

Пример строит временный инфоблок `demo_count` с символьным кодом API: корневой раздел, подраздел и подраздел второго уровня, по одному элементу в каждом. Обе вкладки считают элементы в корневом разделе и в подразделе.

{% list tabs %}

- Классический API

  Метод считает элементы раздела вместе с подразделами на любой глубине.

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $iblock = new CIBlock();
  $iblockId = (int)$iblock->Add([
      'NAME' => 'Демонстрационный инфоблок',
      'CODE' => 'demo_count',
      'API_CODE' => 'democount',
      'IBLOCK_TYPE_ID' => 'news',
      'SITE_ID' => 's1',
      'WORKFLOW' => 'N',
  ]);

  if ($iblockId <= 0)
  {
      throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
  }

  try
  {
      $section = new CIBlockSection();
      $rootId = (int)$section->Add(['NAME' => 'Одежда', 'IBLOCK_ID' => $iblockId]);
      $childId = (int)$section->Add([
          'NAME' => 'Платья',
          'IBLOCK_ID' => $iblockId,
          'IBLOCK_SECTION_ID' => $rootId,
      ]);
      $grandChildId = (int)$section->Add([
          'NAME' => 'Вечерние платья',
          'IBLOCK_ID' => $iblockId,
          'IBLOCK_SECTION_ID' => $childId,
      ]);

      $element = new CIBlockElement();
      foreach (['Шарф' => $rootId, 'Летнее платье' => $childId, 'Платье в пол' => $grandChildId] as $name => $sectionId)
      {
          $element->Add([
              'NAME' => $name,
              'IBLOCK_ID' => $iblockId,
              'IBLOCK_SECTION_ID' => $sectionId,
              'ACTIVE' => 'Y',
          ]);
      }

      echo 'Элементов в корневом разделе: ', CIBlockSection::GetSectionElementsCount($rootId), PHP_EOL;
      echo 'Элементов в подразделе: ', CIBlockSection::GetSectionElementsCount($childId), PHP_EOL;
  }
  finally
  {
      CIBlock::Delete($iblockId);
  }
  ```

- D7

  Тот же подсчет через ORM. Поддерево задают условием по `SECTIONS.LEFT_MARGIN` и `SECTIONS.RIGHT_MARGIN`, считает `queryCountTotal()`.

  ```php
  <?php
  use Bitrix\Iblock\IblockTable;
  use Bitrix\Iblock\Model\Section;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $iblock = new CIBlock();
  $iblockId = (int)$iblock->Add([
      'NAME' => 'Демонстрационный инфоблок',
      'CODE' => 'demo_count',
      'API_CODE' => 'democount',
      'IBLOCK_TYPE_ID' => 'news',
      'SITE_ID' => 's1',
      'WORKFLOW' => 'N',
  ]);

  if ($iblockId <= 0)
  {
      throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
  }

  try
  {
      $section = new CIBlockSection();
      $rootId = (int)$section->Add(['NAME' => 'Одежда', 'IBLOCK_ID' => $iblockId]);
      $childId = (int)$section->Add([
          'NAME' => 'Платья',
          'IBLOCK_ID' => $iblockId,
          'IBLOCK_SECTION_ID' => $rootId,
      ]);
      $grandChildId = (int)$section->Add([
          'NAME' => 'Вечерние платья',
          'IBLOCK_ID' => $iblockId,
          'IBLOCK_SECTION_ID' => $childId,
      ]);

      $element = new CIBlockElement();
      foreach (['Шарф' => $rootId, 'Летнее платье' => $childId, 'Платье в пол' => $grandChildId] as $name => $sectionId)
      {
          $element->Add([
              'NAME' => $name,
              'IBLOCK_ID' => $iblockId,
              'IBLOCK_SECTION_ID' => $sectionId,
              'ACTIVE' => 'Y',
          ]);
      }

      $sectionClass = Section::compileEntityByIblock($iblockId);
      $elementClass = IblockTable::compileEntity('democount')->getDataClass();

      $countInSubtree = static function (int $sectionId) use ($sectionClass, $elementClass): int
      {
          $target = $sectionClass::getByPrimary($sectionId, [
              'select' => ['LEFT_MARGIN', 'RIGHT_MARGIN'],
          ])->fetch();

          if (!$target)
          {
              throw new RuntimeException('Раздел ' . $sectionId . ' не найден');
          }

          $subtreeElementIds = $elementClass::query()
              ->setSelect(['ID'])
              ->where('SECTIONS.LEFT_MARGIN', '>=', $target['LEFT_MARGIN'])
              ->where('SECTIONS.RIGHT_MARGIN', '<=', $target['RIGHT_MARGIN'])
          ;

          return (int)$elementClass::query()
              ->whereIn('ID', $subtreeElementIds)
              ->queryCountTotal()
          ;
      };

      echo 'Элементов в корневом разделе: ', $countInSubtree($rootId), PHP_EOL;
      echo 'Элементов в подразделе: ', $countInSubtree($childId), PHP_EOL;
  }
  finally
  {
      CIBlock::Delete($iblockId);
  }
  ```

{% endlist %}

Код выведет:

```text
Элементов в корневом разделе: 3
Элементов в подразделе: 2
```

## Смотрите также

- [Посчитать разделы](get-count.md)
- [Получить список разделов](get-list.md)
- [Посчитать элементы раздела](../../../modules/iblocks/sections.md#count-elements)
