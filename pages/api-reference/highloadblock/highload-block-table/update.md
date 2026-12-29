---
title: Изменить Highload-блок HighloadBlockTable::update
description: Метод HighloadBlockTable::update меняет имя Highload-блока и переименовывает таблицу его записей. Параметры, ошибки, особенности работы в текущем запросе.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlockTable::update` изменяет описание блока. Если передано новое значение `TABLE_NAME`, метод переименовывает таблицу записей и таблицы множественных полей. Записи при этом сохраняются.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockTable`:

```php
public static function update($primary, array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `int`, `array` | Задает `ID` блока числом или массивом `['ID' => 5]` |
| data\* | `array` | Задает новые значения полей `NAME` и `TABLE_NAME`. Передавайте только те поля, которые меняете |

Допустимые символы и длина описаны в разделе [Требования к имени блока и таблицы](index.md#name-rules).

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\UpdateResult](../../main/orm/data/update-result/index.md). Если значения не прошли проверку, результат содержит ошибки с кодами `BX_EMPTY_REQUIRED`, `BX_INVALID_VALUE` или `TABLE_NAME`. Последний код означает, что в `NAME` передано зарезервированное имя `Collection`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Не задан `ID` блока |
| `Bitrix\Main\SystemException` | Передано вычисляемое поле `FIELDS_COUNT` |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос. Например, передано поле `TABLE_NAME` для блока, которого нет |

## Особенности

- Метод не сообщает, что блока нет. Если передать только `NAME` с несуществующим `ID`, результат будет успешным. Проверьте блок до вызова методом [resolveHighloadblock](resolve-highloadblock.md).
- ORM-класс записей, полученный до смены `TABLE_NAME`, до конца запроса обращается к прежней таблице и выбрасывает `SqlQueryException`. Продолжите работу с записями в новом запросе. Подробнее — в разделе [Обновить ORM-объект после изменения структуры](../../../modules/highloadblocks/architecture.md#update-orm-entity-after-structure-change).
- Свойства инфоблоков типа Справочник хранят имя таблицы. Метод не меняет его в настройках свойств, обновите их сами. Порядок описан в статье [Связи и справочники на Highload-блоках](../../../modules/highloadblocks/relations-and-directories.md).

## Примеры

**Пример.** Код меняет имя блока `Units` на `MeasureUnits`. Имя таблицы остается прежним:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block = HighloadBlockTable::resolveHighloadblock('Units');

if ($block === null)
{
    throw new RuntimeException('Блок Units не найден');
}

$result = HighloadBlockTable::update($block['ID'], [
    'NAME' => 'MeasureUnits',
]);

if ($result->isSuccess())
{
    echo 'Имя изменено';
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

После изменения ORM-класс записей называется `MeasureUnitsTable`. Замените прежнее имя в коде проекта.

## Смотрите также

- [HighloadBlockTable::add](add.md)
- [HighloadBlockTable::compileEntity](compile-entity.md)
