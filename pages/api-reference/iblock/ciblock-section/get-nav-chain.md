---
title: Получить цепочку разделов CIBlockSection::GetNavChain
description: 'Метод CIBlockSection::GetNavChain возвращает цепочку разделов от корня до указанного. Права и активность не проверяет, результат кеширует на время запроса.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

Для нового кода подходит запрос `Section{ID}Table` с условиями по `LEFT_MARGIN` и `RIGHT_MARGIN`. Класс получают методом `Model\Section::compileEntityByIblock()`, как описано в разделе [Получить ORM-класс разделов](../../../modules/iblocks/sections.md#get-orm-class).

Метод `GetNavChain` нужен, когда код уже работает с классическим API или когда кеш метода на время запроса экономит повторные обращения.

{% endnote %}

Метод `CIBlockSection::GetNavChain` возвращает цепочку разделов от корня до указанного раздела включительно. Права пользователя и активность разделов не проверяет.

Сигнатура метода в классе `CIBlockSection`:

```php
public static function GetNavChain(
    $IBLOCK_ID,
    $SECTION_ID,
    $arSelect = [],
    $arrayResult = false
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| IBLOCK_ID\* | `int` | Задает идентификатор инфоблока. Значение `0` отключает проверку принадлежности раздела инфоблоку |
| SECTION_ID\* | `int` | Задает идентификатор последнего раздела в цепочке |
| arSelect | `array` | Задает поля выборки. Пустой массив возвращает все поля |
| arrayResult | `bool` | Значение `true` возвращает массив вместо объекта результата. По умолчанию — `false` |

## Возвращаемое значение

При `arrayResult` равном `true` метод возвращает массив строк, первая строка — раздел верхнего уровня, последняя — указанный раздел.

В остальных случаях метод возвращает объект `CIBlockResult`. Строки читают методами `Fetch()` или `GetNext()`.

В выборку всегда добавляется поле `IBLOCK_SECTION_ID`, даже если его нет в `arSelect`. По этому полю метод поднимается к родителю. Поля `TIMESTAMP_X`, `DATE_CREATE` и `UF_*` в `arSelect` не поддерживаются, неизвестные поля метод пропускает. Если в массиве не осталось известных полей, в строке остается только `IBLOCK_SECTION_ID` — у [GetList](get-list.md) в этом случае возвращаются все поля раздела.

Если раздел не найден, результат пуст.

## Особенности

- Метод не проверяет права пользователя и активность разделов. Цепочка вернется и для скрытого раздела.

- Значение `IBLOCK_ID` равное `0` отключает условие по инфоблоку. Тогда метод находит раздел по идентификатору независимо от инфоблока.

- Результат кешируется на время запроса. Ключ кеша собирается из строки выборки, внутри кеша запись хранится по идентификатору раздела. Вызов с чужим `IBLOCK_ID` запомнит пустой результат для этого раздела, и следующий вызов с правильным инфоблоком и той же выборкой тоже вернет пустую цепочку.

- Цепочка строится циклом по полю `IBLOCK_SECTION_ID`, поэтому границы дерева и уровень вложенности для нее не нужны. Метод работает и тогда, когда границы дерева пересчитаны не полностью.

## Примеры

Пример читает цепочку разделов для раздела `15` инфоблока `2`.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $chain = CIBlockSection::GetNavChain(2, 15, ['ID', 'NAME']);

  $names = [];
  while ($section = $chain->Fetch())
  {
      $names[] = $section['NAME'];
  }

  echo implode(' / ', $names), PHP_EOL;
  ```

- D7

  Та же цепочка через ORM. Раздел ищут по идентификатору, предков отбирают по границам дерева.

  ```php
  <?php
  use Bitrix\Iblock\Model\Section;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $sectionClass = Section::compileEntityByIblock(2);

  $target = $sectionClass::getByPrimary(15, [
      'select' => ['LEFT_MARGIN', 'RIGHT_MARGIN'],
  ])->fetch();

  if (!$target)
  {
      throw new RuntimeException('Раздел 15 не найден');
  }

  $rows = $sectionClass::query()
      ->setSelect(['ID', 'NAME'])
      ->where('LEFT_MARGIN', '<=', $target['LEFT_MARGIN'])
      ->where('RIGHT_MARGIN', '>=', $target['RIGHT_MARGIN'])
      ->setOrder(['LEFT_MARGIN' => 'ASC'])
      ->fetchAll();

  $names = [];
  foreach ($rows as $row)
  {
      $names[] = $row['NAME'];
  }

  echo implode(' / ', $names), PHP_EOL;
  ```

{% endlist %}

Например:

```text
Аксессуары / Ремни / Ремни Мужские
```

## Смотрите также

- [Получить дерево разделов](get-tree-list.md)
- [Получить путь из символьных кодов](get-section-code-path.md)
- [Получить путь к разделу](../../../modules/iblocks/sections.md#get-path)
