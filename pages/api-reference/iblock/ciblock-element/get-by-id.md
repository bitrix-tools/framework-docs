---
title: Получить элемент по идентификатору CIBlockElement::GetByID
description: 'Метод CIBlockElement::GetByID возвращает элемент по идентификатору без проверки прав, активности и инфоблока. Работает как GetList с ID и SHOW_HISTORY.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде читайте элемент через ORM-класс `Element{ApiCode}Table`. Задайте инфоблоку символьный код API и используйте `getByPrimary()`. Без кода API базовые поля читает класс `ElementTable`.

Способы чтения элемента сравнены в разделе [Получить элемент по ID](../../../modules/iblocks/elements.md#get-by-id).

{% endnote %}

Метод `CIBlockElement::GetByID` возвращает один элемент по идентификатору. Внутри он вызывает [GetList](get-list.md) с условием по `ID` и ключом `SHOW_HISTORY`.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function GetByID($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` элемента |

## Возвращаемое значение

Метод возвращает объект `CIBlockResult`. Проверьте результат метода `Fetch()`, чтобы понять, найден ли элемент.

| Результат `Fetch()` | Когда возвращается |
| --- | --- |
| Массив полей | Элемент найден |
| `false` | Элемента нет |

## Особенности

-  Метод находит элемент любого инфоблока. Ограничение по `IBLOCK_ID` в условие не передается.

-  Права пользователя и активность элемента метод не проверяет. Копию документооборота метод тоже находит, потому что передает `SHOW_HISTORY` со значением `Y`.

-  Идентификатор приводится к числу. Для строки, которая не начинается с числа, метод вернет пустой результат.

## Примеры

Пример читает элемент `4` инфоблока с товарами.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $element = CIBlockElement::GetByID(4)->Fetch();

  echo 'NAME: ', $element['NAME'], PHP_EOL;
  echo 'CODE: ', $element['CODE'], PHP_EOL;
  echo 'IBLOCK_ID: ', $element['IBLOCK_ID'], PHP_EOL;
  echo 'IBLOCK_SECTION_ID: ', $element['IBLOCK_SECTION_ID'], PHP_EOL;
  ```

  Например:

  ```text
  NAME: Штаны Полосатый Рейс
  CODE: pants-striped-flight
  IBLOCK_ID: 2
  IBLOCK_SECTION_ID: 8
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\ElementTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $element = ElementTable::getByPrimary(4, [
      'select' => ['NAME', 'CODE', 'IBLOCK_ID', 'IBLOCK_SECTION_ID'],
  ])->fetch();

  echo 'NAME: ', $element['NAME'], PHP_EOL;
  echo 'CODE: ', $element['CODE'], PHP_EOL;
  echo 'IBLOCK_ID: ', $element['IBLOCK_ID'], PHP_EOL;
  echo 'IBLOCK_SECTION_ID: ', $element['IBLOCK_SECTION_ID'], PHP_EOL;
  ```

  Например:

  ```text
  NAME: Штаны Полосатый Рейс
  CODE: pants-striped-flight
  IBLOCK_ID: 2
  IBLOCK_SECTION_ID: 8
  ```

{% endlist %}

## Смотрите также

- [Получить список элементов](get-list.md)
- [Работа с элементами инфоблока](../../../modules/iblocks/elements.md)
- [Получить элемент по ID](../../../modules/iblocks/elements.md#get-by-id)
