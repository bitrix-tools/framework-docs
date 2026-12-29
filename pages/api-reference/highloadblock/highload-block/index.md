---
title: HighloadBlock — объект Highload-блока
description: Класс Bitrix\Highloadblock\HighloadBlock представляет один Highload-блок как объект ORM и возвращает класс для работы с его записями.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Highloadblock`

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

## Когда использовать

Используйте класс `HighloadBlock`, чтобы читать поля блока методами объекта, а не из массива. Объект получают двумя способами:

- `HighloadBlock::wakeUp($id)` создает объект по известному `ID` без запроса к базе данных,
- `HighloadBlockTable::getById($id)->fetchObject()` читает блок и возвращает объект с заполненными полями или `null`.

Если объект не нужен, получите класс записей сразу методом [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md). Он принимает и `ID`, и имя блока.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getEntityDataClass](get-entity-data-class.md) | Возвращает имя ORM-класса записей блока | |

## Наследование {#inheritance}

Класс наследует методы объекта ORM [EntityObject](../../main/orm/objectify/entity-object/index.md). Поля объекта описаны в разделе [Поля](../highload-block-table/index.md#fields) класса `HighloadBlockTable`. Значения читают методами `getId`, `getName` и `getTableName` или общим методом `get` с кодом поля.

## Примеры

**Пример.** Код читает блок `Units` как объект и выводит имя его таблицы:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block =
    HighloadBlockTable::query()
        ->setSelect(['ID', 'NAME', 'TABLE_NAME'])
        ->where('NAME', 'Units')
        ->fetchObject()
;

echo $block === null ? 'Блок не найден' : $block->getTableName();
```

## Смотрите также

- [HighloadBlockTable](../highload-block-table/index.md)
- [Объекты ORM](../../../orm/objects.md)
