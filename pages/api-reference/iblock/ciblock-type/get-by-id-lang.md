---
title: Получить тип с названием на языке CIBlockType::GetByIDLang
description: 'Метод CIBlockType::GetByIDLang возвращает тип инфоблоков с названиями на языке. Поля типа и языка, запасной язык, экранирование значений и замена на TypeLanguageTable.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде названия типов на языках читайте через [TypeLanguageTable](../type-language-table/index.md) с условием по `IBLOCK_TYPE_ID` и `LANGUAGE_ID`. Поля названий разделов и элементов в этой таблице называются `SECTIONS_NAME` и `ELEMENTS_NAME`. Запасной язык, если перевода нет, выбирайте сами: `TypeLanguageTable` его не подставляет.

{% endnote %}

Метод `CIBlockType::GetByIDLang` возвращает тип инфоблоков вместе с названием типа, его разделов и элементов на нужном языке.

Сигнатура метода в классе `CIBlockType`:

```php
public static function GetByIDLang($ID, $LID, $bFindAny = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `string` | Задает идентификатор типа |
| LID\* | `string` | Задает код языка. Метод обрезает значение до двух символов |
| bFindAny | `bool` | Разрешает взять название на языке по умолчанию, если перевода нет. По умолчанию — `true` |

## Возвращаемое значение {#value}

Метод возвращает массив или `false`. Массив содержит поля типа и поля названий на языке.

#|
|| **Ключ** | **Описание** ||
|| ID | Содержит идентификатор типа. Это строка, например `news` ||
|| SECTIONS | Содержит `Y`, если инфоблоки типа могут иметь разделы, иначе `N` ||
|| IN_RSS | Содержит `Y`, если тип выгружается в RSS, иначе `N` ||
|| SORT | Содержит индекс сортировки типа ||
|| IBLOCK_TYPE_ID | Содержит идентификатор типа, тот же, что в ключе `ID` ||
|| EDIT_FILE_BEFORE | Содержит путь от корня сайта к файлу, который подключается перед сохранением элемента ||
|| EDIT_FILE_AFTER | Содержит путь от корня сайта к файлу формы редактирования элемента ||
|| LID | Содержит код языка, на котором получены названия ||
|| NAME | Содержит название типа на языке ||
|| SECTION_NAME | Содержит название разделов типа на языке ||
|| ELEMENT_NAME | Содержит название элементов типа на языке ||
|| ~ID, ~SECTIONS, ~NAME и другие | Содержат исходные значения без экранирования ||
|#

Значения метода экранированы для HTML. Исходные значения лежат в ключах с префиксом `~`, например `~NAME`.

Метод возвращает `false`, если типа нет. Если перевода на нужный язык нет, метод возвращает `false` при `bFindAny` равном `false`. Метод возвращает `false` и тогда, когда у типа нет ни одного названия на языках: запасной запрос не находит строк.

## Особенности

- Код языка метод обрезает до двух символов, а название в кеше ищет по коду с учетом регистра. Передавайте код строчными буквами: `eng` метод ищет как `en` и находит перевод, а `EN` не найдет перевод `en`, и метод вернет язык по умолчанию или `false`.

- Без перевода и при `bFindAny` равном `true` метод берет название на языке по умолчанию. Языки метод перебирает по признаку языка по умолчанию, затем по индексу сортировки.

- Названия разделов и элементов метод возвращает в ключах `SECTION_NAME` и `ELEMENT_NAME`. Те же названия [Add](add.md) принимает в массиве `LANG`. В `TypeLanguageTable` эти поля называются `SECTIONS_NAME` и `ELEMENTS_NAME`.

- Названия кешируются вместе с типом. Если название добавили через `TypeLanguageTable` и не вызвали `TypeTable::cleanCache()`, метод не увидит новый перевод, пока кеш не обновится, и вернет язык по умолчанию или `false`.

## Примеры

Пример читает тип `news` на русском языке, затем запрашивает название на языке `xx` с запасным языком и без него.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $type = CIBlockType::GetByIDLang('news', 'ru');

  if (is_array($type))
  {
      echo $type['NAME'], ' / ', $type['LID'], PHP_EOL;
      echo 'SECTIONS: ', $type['SECTIONS'], ', SORT: ', $type['SORT'], PHP_EOL;
      echo 'SECTION_NAME: ', var_export($type['SECTION_NAME'], true), PHP_EOL;
  }

  $fallback = CIBlockType::GetByIDLang('news', 'xx');
  echo 'Код языка: ', is_array($fallback) ? $fallback['LID'] : 'false', PHP_EOL;

  $strict = CIBlockType::GetByIDLang('news', 'xx', false);
  echo 'xx без запасного языка: ', var_export($strict, true), PHP_EOL;
  ```

  Например:

  ```text
  Новости / ru
  SECTIONS: N, SORT: 200
  SECTION_NAME: ''
  Код языка: ru
  xx без запасного языка: false
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\TypeLanguageTable;
  use Bitrix\Iblock\TypeTable;
  use Bitrix\Main\Loader;
  use Bitrix\Main\Localization\LanguageTable;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $type = TypeTable::getList([
      'select' => ['ID', 'SECTIONS', 'SORT'],
      'filter' => ['=ID' => 'news'],
  ])->fetch();

  $name = TypeLanguageTable::getList([
      'select' => ['LANGUAGE_ID', 'NAME', 'SECTIONS_NAME'],
      'filter' => ['=IBLOCK_TYPE_ID' => 'news', '=LANGUAGE_ID' => 'ru'],
  ])->fetch();

  if ($type && $name)
  {
      echo $name['NAME'], ' / ', $name['LANGUAGE_ID'], PHP_EOL;
      echo 'SECTIONS: ', $type['SECTIONS'], ', SORT: ', $type['SORT'], PHP_EOL;
      echo 'SECTION_NAME: ', var_export($name['SECTIONS_NAME'], true), PHP_EOL;
  }

  $fallback = TypeLanguageTable::getList([
      'select' => ['LANGUAGE_ID'],
      'filter' => ['=IBLOCK_TYPE_ID' => 'news', '=LANGUAGE_ID' => 'xx'],
      'limit' => 1,
  ])->fetch();

  if (!$fallback)
  {
      $languages = LanguageTable::getList([
          'select' => ['LID'],
          'order' => ['DEF' => 'DESC', 'SORT' => 'ASC'],
      ]);

      while ($language = $languages->fetch())
      {
          $fallback = TypeLanguageTable::getList([
              'select' => ['LANGUAGE_ID'],
              'filter' => ['=IBLOCK_TYPE_ID' => 'news', '=LANGUAGE_ID' => $language['LID']],
              'limit' => 1,
          ])->fetch();

          if ($fallback)
          {
              break;
          }
      }
  }

  echo 'Код языка: ', $fallback ? $fallback['LANGUAGE_ID'] : 'false', PHP_EOL;

  $strict = TypeLanguageTable::getList([
      'select' => ['LANGUAGE_ID'],
      'filter' => ['=IBLOCK_TYPE_ID' => 'news', '=LANGUAGE_ID' => 'xx'],
      'limit' => 1,
  ])->fetch();

  echo 'xx без запасного языка: ', empty($strict) ? 'false' : 'true', PHP_EOL;
  ```

  Вывод совпадает с примером классического API.

{% endlist %}

## Смотрите также

- [Получить список типов](get-list.md)
- [Добавить тип](add.md)
- [CIBlockType::GetList()](../../../modules/iblocks/api.md#type-getlist)
