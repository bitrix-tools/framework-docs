---
title: Получить ORM-класс записей HighloadBlock::getEntityDataClass
description: Метод HighloadBlock::getEntityDataClass возвращает имя ORM-класса, через который читают и изменяют записи Highload-блока.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlock::getEntityDataClass` возвращает имя ORM-класса записей блока. Методу достаточно `ID` блока, остальные поля объекта можно не загружать.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlock`:

```php
public function getEntityDataClass()
```

## Возвращаемое значение

Метод возвращает строку с именем класса, например `\UnitsTable` для блока `Units`. Класс наследует [Bitrix\Highloadblock\DataManager](../data-manager/index.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Блока с таким `ID` нет или объект еще не сохранен и не имеет `ID` |

## Примеры

Для примера нужен блок со строковым полем `UF_NAME`. Замените `5` на `ID` своего блока.

**Пример.** Код получает класс записей по `ID` блока и выводит количество записей:

```php
<?php
use Bitrix\Highloadblock\HighloadBlock;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$highloadBlockId = 5;

$dataClass = HighloadBlock::wakeUp($highloadBlockId)->getEntityDataClass();

echo $dataClass::getCount();
```

## Смотрите также

- [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md)
- [DataManager](../data-manager/index.md)
