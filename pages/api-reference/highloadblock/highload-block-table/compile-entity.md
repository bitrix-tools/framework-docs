---
title: Получить ORM-класс записей HighloadBlockTable::compileEntity
description: Метод HighloadBlockTable::compileEntity собирает ORM-описание записей Highload-блока с его пользовательскими полями. Из описания получают класс для выборки и записи.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlockTable::compileEntity` возвращает ORM-описание записей блока. Вызовите у результата метод [getDataClass](../../main/orm/entity/get-data-class.md), чтобы получить имя класса для выборки и изменения записей.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockTable`:

```php
public static function compileEntity($hlblock, bool $force = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

#|
|| **Параметр** | **Тип** | **Описание** ||
|| hlblock\* | `int`, `string`, `array` | Задает блок одним из способов:

- число или строка, которая начинается с цифры, — `ID` блока,

- другая непустая строка — имя блока из поля `NAME`,

- массив — описание блока с ключами `ID`, `NAME` и `TABLE_NAME` ||
|| force | `bool` | Собирает описание заново, если оно уже есть в текущем запросе. Передайте `true` после изменения полей блока. По умолчанию — `false` ||
|#

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Entity](../../main/orm/entity/index.md). В описании есть поля:

- `ID` — идентификатор записи,
- пользовательские поля блока с их кодами,
- `<код поля>_SINGLE` — отдельное значение множественного поля, по нему фильтруют записи,
- `<код поля>_REF` — связь с записью, на которую указывает одиночное поле типа `hlblock`.

Метод `getDataClass` для блока `Units` возвращает строку `\UnitsTable`. Этот класс наследует [Bitrix\Highloadblock\DataManager](../data-manager/index.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Блок не найден или в массиве нет ключа `ID`, `NAME` либо `TABLE_NAME` |

## Особенности

- С аргументом `force`, равным `true`, метод обновляет состав полей, но не имя таблицы. После смены `TABLE_NAME` продолжите работу в новом запросе. Подробнее — в разделе [Обновить ORM-объект после изменения структуры](../../../modules/highloadblocks/architecture.md#update-orm-entity-after-structure-change).
- Метод не проверяет права пользователя на блок. Права возвращает метод [getOperationsName](../highload-block-rights-table/get-operations-name.md).

## Примеры

Для примера нужен блок `Units` со строковыми полями `UF_NAME` и `UF_CODE`.

**Пример.** Код получает ORM-класс записей и выводит названия и коды единиц измерения:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$unitsClass = HighloadBlockTable::compileEntity('Units')->getDataClass();

$units = $unitsClass::getList([
    'select' => ['ID', 'UF_NAME', 'UF_CODE'],
    'order' => ['UF_NAME' => 'ASC'],
])->fetchAll();

foreach ($units as $unit)
{
    echo $unit['UF_NAME'] . ' — ' . $unit['UF_CODE'] . PHP_EOL;
}
```

## Смотрите также

- [HighloadBlock::getEntityDataClass](../highload-block/get-entity-data-class.md)
- [Работа с записями](../../../modules/highloadblocks/records.md)
