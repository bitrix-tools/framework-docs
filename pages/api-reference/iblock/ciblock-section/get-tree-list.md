---
title: Получить дерево разделов CIBlockSection::GetTreeList
description: 'Метод CIBlockSection::GetTreeList возвращает разделы в порядке обхода дерева. Порядок задает сортировка по левой границе, фильтр и выборка передаются в GetList.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

Для нового кода подходит запрос `Section{ID}Table` с сортировкой по `LEFT_MARGIN`. Класс получают методом `Model\Section::compileEntityByIblock()`, как описано в разделе [Получить ORM-класс разделов](../../../modules/iblocks/sections.md#get-orm-class). ORM не проверяет права.

Метод `GetTreeList` нужен, когда порядок обхода дерева задает классический API и права пользователя учитываются при выборке.

{% endnote %}

Метод `CIBlockSection::GetTreeList` возвращает разделы в порядке обхода дерева. Внутри вызывает [GetList](get-list.md) с сортировкой по `left_margin`.

Сигнатура метода в классе `CIBlockSection`:

```php
public static function GetTreeList(
    $arFilter = [],
    $arSelect = []
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arFilter | `array` | Задает фильтр. Ключи и ловушки описаны в разделе [Ключи фильтра](get-list.md#filter) |
| arSelect | `array` | Задает поля выборки. Пустой массив возвращает все поля |

## Возвращаемое значение

Метод возвращает объект `CIBlockResult`. Строки читают методами `Fetch()` или `GetNext()`.

Порядок строк соответствует обходу дерева. Поля `LEFT_MARGIN` и `DEPTH_LEVEL` позволяют восстановить вложенность.

## Особенности

- Чтобы получить дерево одного инфоблока, передайте `IBLOCK_ID` в фильтре. Без него метод вернет разделы всех инфоблоков, порядок между ними не имеет смысла.

- Права пользователя проверяются так же, как в [GetList](get-list.md). Отключает проверку ключ `'CHECK_PERMISSIONS' => 'N'`.

- Постраничный режим метод не поддерживает. Все строки читаются одним запросом.

- Метод не строит дерево в виде вложенных массивов. Вложенность восстанавливают по `DEPTH_LEVEL` и границам.

## Примеры

Пример выводит разделы инфоблока `2` в порядке дерева вместе с уровнем вложенности.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $result = CIBlockSection::GetTreeList(
      ['IBLOCK_ID' => 2],
      ['ID', 'NAME', 'DEPTH_LEVEL']
  );

  while ($section = $result->Fetch())
  {
      echo $section['DEPTH_LEVEL'], ' — ', trim($section['NAME']), PHP_EOL;
  }
  ```

- D7

  Тот же обход дерева через ORM.

  ```php
  <?php
  use Bitrix\Iblock\Model\Section;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $sectionClass = Section::compileEntityByIblock(2);

  $rows = $sectionClass::query()
      ->setSelect(['ID', 'NAME', 'DEPTH_LEVEL'])
      ->setOrder(['LEFT_MARGIN' => 'ASC'])
      ->fetchAll();

  foreach ($rows as $row)
  {
      echo $row['DEPTH_LEVEL'], ' — ', trim($row['NAME']), PHP_EOL;
  }
  ```

{% endlist %}

Например:

```text
1 — Обувь
2 — Пантолеты
2 — Тапочки
2 — Туфли
3 — Туфли Женские
3 — Туфли Мужские
1 — Платья
1 — Штаны
1 — Нижнее белье
1 — Футболки
1 — Спортивная Одежда
1 — Аксессуары
2 — Ремни
3 — Ремни Женские
3 — Ремни Мужские
```

## Смотрите также

- [Получить список разделов](get-list.md)
- [Получить цепочку разделов](get-nav-chain.md)
- [Получить дерево разделов](../../../modules/iblocks/sections.md#get-tree)
