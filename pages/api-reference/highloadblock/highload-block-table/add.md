---
title: Создать Highload-блок HighloadBlockTable::add
description: Метод HighloadBlockTable::add создает Highload-блок и таблицу для его записей. Параметры, ошибки проверки имени и пример.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlockTable::add` создает блок и таблицу для его записей. В новой таблице есть только поле `ID`. Остальные поля добавляет класс `CUserTypeEntity`, пример приведен в статье [Создание, настройка и перенос Highload-блоков](../../../modules/highloadblocks/manage-highloadblocks.md).

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockTable`:

```php
public static function add(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает поля блока `имя поля => значение` |

Ключи массива `data`:

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

#|
|| **Ключ** | **Описание** ||
|| NAME\*<br>`string` | Задает имя блока. Из имени `Units` получится ORM-класс записей `UnitsTable` ||
|| TABLE_NAME\*<br>`string` | Задает имя таблицы, которую создаст метод ||
|#

Допустимые символы и длина описаны в разделе [Требования к имени блока и таблицы](index.md#name-rules).

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\AddResult](../../main/orm/data/add-result/index.md). При успехе метод [getId](../../main/orm/data/add-result/get-id.md) возвращает `ID` блока.

Коды ошибок в результате:

| Код | Когда возникает |
| --- | --- |
| `BX_EMPTY_REQUIRED` | Не заполнено поле `NAME` или `TABLE_NAME` |
| `BX_INVALID_VALUE` | Значение не прошло проверку символов, длины или уникальности, либо таблица с таким именем уже есть в базе данных |
| `TABLE_NAME` | Поле `NAME` равно `Collection` в любом регистре. Это имя зарезервировано |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос на сохранение блока |
| `Bitrix\Main\SystemException` | Передано вычисляемое поле `FIELDS_COUNT` |

## Особенности

- Если база данных не смогла создать таблицу, блок не сохраняется, а результат содержит ошибку.
- Ключи, которых нет в [полях класса](index.md#fields), метод пропускает без ошибки.
- Права на новый блок и названия на языках сайта метод не создает. Их добавляют через [HighloadBlockRightsTable](../highload-block-rights-table/index.md) и [HighloadBlockLangTable](../highload-block-lang-table/index.md).

## Примеры

**Пример.** Код создает блок `Units` для единиц измерения и выводит его `ID` или ошибки:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$result = HighloadBlockTable::add([
    'NAME' => 'Units',
    'TABLE_NAME' => 'demo_units',
]);

if ($result->isSuccess())
{
    echo 'Создан блок с ID ' . $result->getId();
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [HighloadBlockTable::compileEntityId](compile-entity-id.md)
- [HighloadBlockTable::update](update.md)
- [HighloadBlockTable::delete](delete.md)
