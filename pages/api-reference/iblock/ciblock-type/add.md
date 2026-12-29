---
title: Добавить тип инфоблоков CIBlockType::Add
description: 'Метод CIBlockType::Add создает тип инфоблоков и возвращает его идентификатор. Обязательные поля, названия на языках, значения SECTIONS и IN_RSS, проверка полей и ошибки.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде создавайте тип D7-методами `TypeTable::add()` и `TypeLanguageTable::add()`. После изменения названий вызывайте `TypeTable::cleanCache()`. Допустимые символы идентификатора метод `TypeTable::add()` не проверяет, поэтому проверьте их в своем коде. Порядок создания типа показан в разделе [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type).

{% endnote %}

Метод `CIBlockType::Add` создает тип инфоблоков и возвращает его идентификатор. Метод вызывают у объекта класса, а текст ошибки читают методом [getLastError](get-last-error.md).

Сигнатура метода в классе `CIBlockType`:

```php
public function Add($arFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arFields\* | `array` | Задает поля типа и названия на языках |

## Ключи массива полей {#fields}

Метод записывает в таблицу типа ключи, для которых есть колонка, и отдельно обрабатывает ключ `LANG`. Остальные ключи, для которых колонки нет, метод пропускает.

#|
|| **Ключ** | **Описание** ||
|| ID\* | Задает идентификатор типа. Допустимы латинские буквы, цифры и знак подчеркивания. Тип с таким идентификатором еще не должен существовать ||
|| LANG\* | Задает названия на языках массивом вида `['ru' => ['NAME' => '…']]`. Нужно хотя бы одно название ||
|| SECTIONS | Разрешает инфоблокам типа иметь разделы. Значение `Y` метод сохраняет, любое другое записывает как `N` ||
|| IN_RSS | Включает выгрузку типа в RSS. Значение `Y` метод сохраняет, любое другое записывает как `N` ||
|| SORT | Задает индекс сортировки типа. Значение по умолчанию — `500`, его задает таблица базы данных ||
|| EDIT_FILE_BEFORE | Задает путь от корня сайта к PHP-файлу, который подключается перед сохранением элемента и может изменить его поля ||
|| EDIT_FILE_AFTER | Задает путь от корня сайта к PHP-файлу с формой редактирования элемента ||
|#

Массив `LANG` содержит по элементу на каждый язык. Ключ элемента — код языка из таблицы языков системы.

#|
|| **Ключ** | **Описание** ||
|| NAME\* | Задает название типа на этом языке. Пустое значение дает ошибку ||
|| SECTION_NAME | Задает название разделов типа на этом языке ||
|| ELEMENT_NAME | Задает название элементов типа на этом языке ||
|#

## Возвращаемое значение

Метод возвращает идентификатор созданного типа строкой. Если проверка полей не прошла, метод возвращает `false`.

Текст ошибки метод сохраняет в свойстве объекта, его читают методом [getLastError](get-last-error.md).

## Особенности

- Ключи `SECTIONS` и `IN_RSS` получают значение `N`, если переданное значение не равно `Y`. Значения `1`, `true` и `y` метод тоже записывает как `N`.

- Проверка полей требует непустой `ID`, латинские буквы, цифры и знак подчеркивания в нем, а также уникальность идентификатора. Занятый идентификатор дает ошибку, тип с ним не создается.

- Для каждого языка в `LANG` ключ `NAME` обязателен. Пустое название дает ошибку с кодом языка.

- Язык, которого нет в таблице языков системы, метод молча пропускает. Название для такого языка не сохраняется, остальные языки записываются.

- Названия длиннее 100 символов метод обрезает до 100 символов.

- Файл `EDIT_FILE_BEFORE` или `EDIT_FILE_AFTER`, заданный в настройках инфоблока, важнее файла того же ключа в типе.

- Сброс кеша типов метод выполняет после записи.

## Примеры

Пример создает тип инфоблоков с русским названием. Модуль `iblock` уже подключен.

```php
$type = new CIBlockType();

$created = $type->Add([
    'ID' => 'clothing',
    'LANG' => [
        'ru' => ['NAME' => 'Одежда', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы'],
    ],
]);

if ($created === false)
{
    throw new RuntimeException(strip_tags($type->getLastError()));
}

echo 'Тип создан: ', $created, PHP_EOL;
```

### Создать тип с названиями на двух языках

Пример создает тип `demo_add` с названиями на русском и английском языках, выводит значения `SECTIONS` и `IN_RSS` по умолчанию, читает названия из `TypeLanguageTable` и удаляет тип в блоке `finally`.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Iblock\TypeLanguageTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $type = new CIBlockType();
  $created = null;

  try
  {
      $created = $type->Add([
          'ID' => 'demo_add',
          'LANG' => [
              'ru' => ['NAME' => 'Одежда', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы'],
              'en' => ['NAME' => 'Clothing', 'SECTION_NAME' => 'Sections', 'ELEMENT_NAME' => 'Elements'],
          ],
      ]);

      if ($created === false)
      {
          echo 'Ошибка: ', strip_tags($type->getLastError()), PHP_EOL;

          return;
      }

      $row = CIBlockType::GetList([], ['=ID' => $created])->Fetch();
      echo 'SECTIONS: ', $row['SECTIONS'], ', IN_RSS: ', $row['IN_RSS'], PHP_EOL;

      $names = TypeLanguageTable::getList([
          'filter' => ['=IBLOCK_TYPE_ID' => $created],
          'select' => ['LANGUAGE_ID', 'NAME', 'SECTIONS_NAME', 'ELEMENTS_NAME'],
          'order' => ['LANGUAGE_ID' => 'ASC'],
      ]);

      while ($name = $names->fetch())
      {
          echo $name['LANGUAGE_ID'], ': ', $name['NAME'], ' / ', $name['SECTIONS_NAME'], ' / ', $name['ELEMENTS_NAME'], PHP_EOL;
      }
  }
  finally
  {
      if ($created)
      {
          CIBlockType::Delete($created);
      }
  }
  ```

  Код выведет:

  ```text
  SECTIONS: N, IN_RSS: N
  en: Clothing / Sections / Elements
  ru: Одежда / Разделы / Элементы
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\TypeLanguageTable;
  use Bitrix\Iblock\TypeTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $typeId = 'demo_add';
  $created = false;

  try
  {
      $result = TypeTable::add(['ID' => $typeId, 'SECTIONS' => 'N', 'SORT' => 500]);

      if (!$result->isSuccess())
      {
          throw new RuntimeException(implode('; ', $result->getErrorMessages()));
      }

      $created = true;

      $names = [
          'ru' => ['Одежда', 'Разделы', 'Элементы'],
          'en' => ['Clothing', 'Sections', 'Elements'],
      ];

      foreach ($names as $languageId => [$name, $sectionsName, $elementsName])
      {
          $languageResult = TypeLanguageTable::add([
              'IBLOCK_TYPE_ID' => $typeId,
              'LANGUAGE_ID' => $languageId,
              'NAME' => $name,
              'SECTIONS_NAME' => $sectionsName,
              'ELEMENTS_NAME' => $elementsName,
          ]);

          if (!$languageResult->isSuccess())
          {
              throw new RuntimeException(implode('; ', $languageResult->getErrorMessages()));
          }
      }

      TypeTable::cleanCache();

      $row = TypeTable::getList([
          'select' => ['SECTIONS', 'IN_RSS'],
          'filter' => ['=ID' => $typeId],
      ])->fetch();

      echo 'SECTIONS: ', $row['SECTIONS'], ', IN_RSS: ', $row['IN_RSS'], PHP_EOL;

      $readNames = TypeLanguageTable::getList([
          'select' => ['LANGUAGE_ID', 'NAME', 'SECTIONS_NAME', 'ELEMENTS_NAME'],
          'filter' => ['=IBLOCK_TYPE_ID' => $typeId],
          'order' => ['LANGUAGE_ID' => 'ASC'],
      ]);

      while ($name = $readNames->fetch())
      {
          echo $name['LANGUAGE_ID'], ': ', $name['NAME'], ' / ', $name['SECTIONS_NAME'], ' / ', $name['ELEMENTS_NAME'], PHP_EOL;
      }
  }
  finally
  {
      if ($created)
      {
          CIBlockType::Delete($typeId);
      }
  }
  ```

  Вывод совпадает с примером классического API.

{% endlist %}

## Смотрите также

- [Изменить тип](update.md)
- [Удалить тип](delete.md)
- [Получить текст последней ошибки](get-last-error.md)
- [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type)
