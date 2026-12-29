---
title: Составить имя таблицы справочника CIBlockPropertyDirectory::createHighloadTableName
description: Метод CIBlockPropertyDirectory::createHighloadTableName добавляет к имени префикс b_hlbd_ и обрезает результат до 30 символов.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `CIBlockPropertyDirectory::createHighloadTableName` составляет имя таблицы для Highload-блока, который будет справочником инфоблока. Метод не создает таблицу. Передайте результат в поле `TABLE_NAME` метода [HighloadBlockTable::add](../highload-block-table/add.md).

Сигнатура метода в классе `CIBlockPropertyDirectory`:

```php
public static function createHighloadTableName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя справочника. Используйте строчные латинские буквы, цифры и знак подчеркивания |

## Возвращаемое значение

Метод возвращает строку с префиксом `b_hlbd_`, например `b_hlbd_units` для имени `units`. Если передана пустая строка или строка из пробелов, метод возвращает `false`.

## Особенности

- Метод обрезает результат до 30 символов вместе с префиксом. Имена, у которых совпадают первые 23 символа, дадут одинаковый результат.
- Метод не проверяет символы и не меняет регистр. Для имени `Units` он вернет `b_hlbd_Units`, и `HighloadBlockTable::add` отклонит это значение. Приведите имя к нижнему регистру до вызова.
- Метод не проверяет, занято ли имя таблицы. Это проверяет `HighloadBlockTable::add`.

## Примеры

**Пример.** Код создает Highload-блок `UnitsDirectory` с таблицей `b_hlbd_units_directory`:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$result = HighloadBlockTable::add([
    'NAME' => 'UnitsDirectory',
    'TABLE_NAME' => CIBlockPropertyDirectory::createHighloadTableName('units_directory'),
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

После создания добавьте в блок поля справочника. Обязательное из них — `UF_XML_ID`.

## Смотрите также

- [Связи и справочники на Highload-блоках](../../../modules/highloadblocks/relations-and-directories.md)
