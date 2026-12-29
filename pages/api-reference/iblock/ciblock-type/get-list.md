---
title: Получить список типов инфоблоков CIBlockType::GetList
description: 'Метод CIBlockType::GetList возвращает типы инфоблоков по фильтру и сортировке. Ключи фильтра, маска в ID и NAME, сортировка по названию на языке, кеш и современная замена.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде читайте типы через ORM-класс `TypeTable`. Его метод `getList()` возвращает те же поля типа, настраивать ничего не нужно. Названия типов на языках хранит `TypeLanguageTable`. Замена метода описана в разделе [CIBlockType::GetList()](../../../modules/iblocks/api.md#type-getlist).

{% endnote %}

Метод `CIBlockType::GetList` возвращает типы инфоблоков, которые подходят под фильтр, и сортирует их. Права пользователя метод не проверяет.

Сигнатура метода в классе `CIBlockType`:

```php
public static function GetList($arOrder = array("SORT" => "ASC"), $arFilter = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arOrder | `array` | Задает [сортировку](#order) массивом вида `['поле' => 'направление']`. По умолчанию — `['SORT' => 'ASC']` |
| arFilter | `array` | Задает [фильтр](#filter) массивом вида `['ключ' => 'значение']`. По умолчанию — пустой массив |

## Ключи фильтра {#filter}

Метод объединяет условия через И и сравнивает имена ключей без учета регистра. Ключ, которого нет в таблице, метод пропускает молча, поэтому такой фильтр не сужает выборку. Значение-строку нулевой длины метод тоже пропускает.

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `ID` | `LIKE` | Отбирает по идентификатору типа без учета регистра. Символы `%` и `_` работают как маска |
| `=ID` | Точное сравнение или `IN` | Отбирает по идентификатору типа. Строку метод сравнивает точно, маска не работает. Массив строк отбирает типы с любым из перечисленных идентификаторов |
| `NAME` | `LIKE` | Отбирает по названию типа на языке из ключа `LANGUAGE_ID`. Символы `%` и `_` работают как маска, значение ищется внутри названия |
| `LANGUAGE_ID` | Точное сравнение | Отбирает по коду языка названия. Метод сверяет значение с полем `LID` |

## Поля сортировки {#order}

Метод приводит имя поля и направление к одному регистру, поэтому `ASC` и `asc` равнозначны. Направление, отличное от `desc`, метод заменяет на `asc`.

| Поле | Описание |
| --- | --- |
| `ID` | Сортирует по идентификатору типа |
| `NAME` | Сортирует по названию на языке из фильтра |
| Другое | Сортирует по индексу сортировки `SORT` |

## Возвращаемое значение {#value}

Метод возвращает объект `CDBResult`. Строки читают методом `Fetch()`.

Строка содержит поля типа и, если сортировка идет по названию, поле `NAME`.

#|
|| **Ключ** | **Описание** ||
|| ID | Содержит идентификатор типа. Это строка, например `news` ||
|| SECTIONS | Содержит `Y`, если инфоблоки типа могут иметь разделы, иначе `N` ||
|| IN_RSS | Содержит `Y`, если тип выгружается в RSS, иначе `N` ||
|| SORT | Содержит индекс сортировки типа ||
|| EDIT_FILE_BEFORE | Содержит путь от корня сайта к файлу, который подключается перед сохранением элемента ||
|| EDIT_FILE_AFTER | Содержит путь от корня сайта к файлу формы редактирования элемента ||
|| NAME | Содержит название типа на языке из фильтра. Ключ есть, только когда сортировка идет по `NAME` ||
|#

## Особенности

- Ключ `=ID` с пустым массивом не добавляет условие, и метод возвращает все типы.

- Сортировка по `NAME` без ключа `LANGUAGE_ID` повторяет тип для каждого языка, у которого есть название. Название типа на нужном языке возвращает [GetByIDLang](get-by-id-lang.md).

- Результат метод кеширует, если кеширование типов инфоблоков включено в настройках. Ключ кеша зависит от текста запроса.

## Примеры

Пример читает типы `news` и `catalog` по идентификаторам, а затем название типа `news` на русском языке.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $types = CIBlockType::GetList(['SORT' => 'ASC'], ['=ID' => ['news', 'catalog']]);

  while ($type = $types->Fetch())
  {
      echo $type['ID'], ' | ', $type['SECTIONS'], ' | ', $type['SORT'], PHP_EOL;
  }

  $named = CIBlockType::GetList(['NAME' => 'ASC'], ['=ID' => 'news', 'LANGUAGE_ID' => 'ru'])->Fetch();

  echo 'NAME: ', var_export($named['NAME'] ?? null, true), PHP_EOL;
  ```

  Например:

  ```text
  catalog | Y | 100
  news | N | 200
  NAME: 'Новости'
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\TypeLanguageTable;
  use Bitrix\Iblock\TypeTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $types = TypeTable::getList([
      'select' => ['ID', 'SECTIONS', 'SORT'],
      'filter' => ['@ID' => ['news', 'catalog']],
      'order' => ['SORT' => 'ASC'],
  ]);

  while ($type = $types->fetch())
  {
      echo $type['ID'], ' | ', $type['SECTIONS'], ' | ', $type['SORT'], PHP_EOL;
  }

  $named = TypeLanguageTable::getList([
      'select' => ['NAME'],
      'filter' => ['=IBLOCK_TYPE_ID' => 'news', '=LANGUAGE_ID' => 'ru'],
  ])->fetch();

  echo 'NAME: ', var_export($named['NAME'] ?? null, true), PHP_EOL;
  ```

  Вывод совпадает с примером классического API.

{% endlist %}

## Смотрите также

- [Получить тип с названием на языке](get-by-id-lang.md)
- [CIBlockType::GetList()](../../../modules/iblocks/api.md#type-getlist)
