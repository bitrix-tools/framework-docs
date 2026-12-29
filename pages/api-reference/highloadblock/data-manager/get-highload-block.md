---
title: Получить описание блока DataManager::getHighloadBlock
description: Метод getHighloadBlock ORM-класса записей возвращает ID, имя и таблицу Highload-блока, для которого создан класс.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `getHighloadBlock` возвращает описание блока, для которого создан ORM-класс записей. Используйте его, если код получил имя класса и должен узнать, к какому блоку он относится.

Сигнатура метода в классе `Bitrix\Highloadblock\DataManager`:

```php
public static function getHighloadBlock()
```

## Возвращаемое значение

Метод возвращает массив с описанием блока. Если класс получен по `ID` или имени блока, в массиве есть ключи:

#|
|| **Ключ** | **Описание** ||
|| ID<br>`string` | Содержит идентификатор блока ||
|| NAME<br>`string` | Содержит имя блока ||
|| TABLE_NAME<br>`string` | Содержит имя таблицы с записями ||
|#

Если в [compileEntity](../highload-block-table/compile-entity.md) передали массив, метод вернет этот же массив. У самого класса `Bitrix\Highloadblock\DataManager` метод возвращает `null`.

## Примеры

**Пример.** Код выводит имя и таблицу блока по его ORM-классу записей:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$unitsClass = HighloadBlockTable::compileEntity('Units')->getDataClass();

$block = $unitsClass::getHighloadBlock();

echo $block['NAME'] . ', ' . $block['TABLE_NAME'];
```

## Смотрите также

- [HighloadBlockTable::resolveHighloadblock](../highload-block-table/resolve-highloadblock.md)
