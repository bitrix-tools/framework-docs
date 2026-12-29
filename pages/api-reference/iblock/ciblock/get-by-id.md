---
title: Получить инфоблок по идентификатору CIBlock::GetByID
description: 'Метод CIBlock::GetByID возвращает инфоблок по идентификатору и проверяет права пользователя. Значения идентификатора, которые снимают условие выборки.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде читайте инфоблок через ORM-класс `IblockTable`. Его метод `getByPrimary()` возвращает запись по первичному ключу и не проверяет права пользователя. Условия перехода на ORM описаны в статье [Как выбрать API инфоблоков](../../../modules/iblocks/api.md).

Метод `GetByID` нужен, если результат зависит от прав текущего пользователя. Как проверить права отдельно, описано в разделе [Проверить право на инфоблок](../../../security/access-control.md#check-iblock-right).

{% endnote %}

Метод `CIBlock::GetByID` возвращает один инфоблок по идентификатору. Он построен на `CIBlock::GetList`: передает ему фильтр по ключу `ID`, поэтому проверяет права текущего пользователя.

Сигнатура метода в классе `CIBlock`:

```php
public static function GetByID($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор инфоблока. Значение попадает в фильтр метода `GetList` без приведения к числу |

## Возвращаемое значение

Метод возвращает объект `CDBResult` с одной строкой. Поля строки те же, что у метода [GetList](get-list.md#value). Если инфоблок не найден или недоступен пользователю, результат не содержит строк.

## Особенности

-  Идентификатор попадает в фильтр без проверки. Пустая строка вместо идентификатора снимает условие выборки, и метод возвращает все доступные пользователю инфоблоки. Приводите значение к числу или проверяйте его до вызова.

-  Значение `0` и значение `false` дают пустой результат. Для `0` условие сравнивает идентификатор с нулем, для `false` условие ищет пустой идентификатор.

-  Проверку прав метод не отключает. Отбор по правам выполняет `GetList` со значениями по умолчанию.

## Примеры

Пример читает инфоблок с идентификатором `1`.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $iblockId = 1;
  $iblock = CIBlock::GetByID($iblockId)->Fetch();

  foreach (['ID', 'IBLOCK_TYPE_ID', 'CODE', 'VERSION', 'ACTIVE'] as $key)
  {
      echo $key, ': ', var_export($iblock[$key] ?? null, true), PHP_EOL;
  }
  ```

  Например:

  ```text
  ID: '1'
  IBLOCK_TYPE_ID: 'news'
  CODE: 'news'
  VERSION: '1'
  ACTIVE: 'Y'
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\IblockTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $iblockId = 1;
  $iblock = IblockTable::getByPrimary($iblockId, [
      'select' => ['ID', 'IBLOCK_TYPE_ID', 'CODE', 'VERSION', 'ACTIVE'],
  ])->fetch();

  foreach (['ID', 'IBLOCK_TYPE_ID', 'CODE', 'VERSION', 'ACTIVE'] as $key)
  {
      echo $key, ': ', var_export($iblock[$key] ?? null, true), PHP_EOL;
  }
  ```

  Вывод совпадает с примером классического API.

{% endlist %}

## Смотрите также

- [Получить список инфоблоков](get-list.md)
- [Получить поля и настройки инфоблока](get-array-by-id.md)
- [Проверить право на инфоблок](../../../security/access-control.md#check-iblock-right)
