---
title: Получить описание Highload-блока HighloadBlockTable::resolveHighloadblock
description: Метод HighloadBlockTable::resolveHighloadblock возвращает массив с ID, именем и таблицей Highload-блока по идентификатору или имени либо null.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlockTable::resolveHighloadblock` находит блок по `ID` или имени и возвращает его описание. Используйте метод, чтобы проверить, что блок существует.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockTable`:

```php
public static function resolveHighloadblock($hlblock)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

#|
|| **Параметр** | **Тип** | **Описание** ||
|| hlblock\* | `int`, `string`, `array` | Задает блок одним из способов:

- число или строка, которая начинается с цифры, — `ID` блока,

- другая непустая строка — имя блока из поля `NAME`,

- массив — готовое описание с ключами `ID`, `NAME` и `TABLE_NAME` ||
|#

## Возвращаемое значение

Метод возвращает массив с описанием блока:

#|
|| **Ключ** | **Описание** ||
|| ID<br>`string` | Содержит идентификатор блока ||
|| NAME<br>`string` | Содержит имя блока ||
|| TABLE_NAME<br>`string` | Содержит имя таблицы с записями ||
|#

Метод возвращает `null`, если блок не найден, передана пустая строка или в массиве нет одного из трех ключей.

## Особенности

- Метод кеширует найденное описание. Изменяйте блок методами [add](add.md), [update](update.md) и [delete](delete.md), они очищают кеш. После прямого запроса к базе данных метод может вернуть прежнее описание.
- Переданный массив метод не сверяет с базой данных. Он проверяет только ключи и символы в `NAME`.

## Примеры

**Пример.** Код проверяет, что блок `Units` существует, и выводит имя его таблицы:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block = HighloadBlockTable::resolveHighloadblock('Units');

echo $block === null ? 'Блок не найден' : $block['TABLE_NAME'];
```

## Смотрите также

- [HighloadBlockTable::compileEntity](compile-entity.md)
