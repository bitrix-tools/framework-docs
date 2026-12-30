---
title: Удалить названия типа инфоблоков TypeLanguageTable::deleteByIblockTypeId
description: 'Метод TypeLanguageTable::deleteByIblockTypeId удаляет названия типа инфоблоков на всех языках одним SQL-запросом и возвращает успешный DeleteResult.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `TypeLanguageTable::deleteByIblockTypeId` удаляет названия типа инфоблоков на всех языках одним запросом `DELETE`. При удалении типа метод вызывается из [TypeTable::delete()](../type-table/index.md#methods). Отдельный вызов нужен, чтобы заменить весь набор названий типа или очистить переводы перед новым набором.

Сигнатура метода в классе `Bitrix\Iblock\TypeLanguageTable`:

```php
public static function deleteByIblockTypeId($iblockTypeId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iblockTypeId\* | `string` | Идентификатор типа инфоблоков, например `news` |

## Возвращаемое значение

Метод всегда возвращает объект `Bitrix\Main\ORM\Data\DeleteResult` с признаком успеха, даже если записей с таким типом не было.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\DB\SqlQueryException` | Ошибка базы данных при выполнении запроса `DELETE` |

## Особенности

- Метод выполняет один запрос `DELETE` напрямую через соединение и не вызывает события ORM. Запрос удаляет только названия из таблицы названий, тип инфоблоков остается.

- Метод не сбрасывает кеш запросов `TypeLanguageTable::getList()` с ключом `cache`: результат остается прежним, пока его не сбросит `TypeLanguageTable::cleanCache()`.

- Кеш `CIBlockType` метод тоже не сбрасывает: после удаления `CIBlockType` продолжает отдавать старые названия, поэтому вызовите [TypeTable::cleanCache()](../type-table/clean-cache.md).

## Примеры

Пример создает временный тип и удаляет его в блоке `finally`.

### Удалить названия типа на всех языках

Код создает временный тип с названиями на русском и английском языках, удаляет названия методом `deleteByIblockTypeId` и выводит число записей до и после удаления. Тип после этого остается.

```php
<?php
use Bitrix\Iblock\TypeLanguageTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_type_language_delete';

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => [
            'ru' => ['NAME' => 'Демонстрационный тип'],
            'en' => ['NAME' => 'Demo type'],
        ],
    ]);

    $filter = ['=IBLOCK_TYPE_ID' => $typeId];
    $before = TypeLanguageTable::getList(['select' => ['LANGUAGE_ID'], 'filter' => $filter])->fetchAll();
    echo 'Названий до удаления: ', count($before), PHP_EOL;

    $result = TypeLanguageTable::deleteByIblockTypeId($typeId);
    echo 'Результат: ', var_export($result->isSuccess(), true), PHP_EOL;

    $after = TypeLanguageTable::getList(['select' => ['LANGUAGE_ID'], 'filter' => $filter])->fetchAll();
    echo 'Названий после удаления: ', count($after), PHP_EOL;

    echo 'Тип остался: ', var_export((bool)TypeTable::getByPrimary($typeId)->fetch(), true), PHP_EOL;
}
finally
{
    $type->Delete($typeId);
    TypeTable::cleanCache();
}
```

Код выведет:

```text
Названий до удаления: 2
Результат: true
Названий после удаления: 0
Тип остался: true
```

## Смотрите также

- [TypeLanguageTable](index.md)
- [CIBlockType::Delete](../ciblock-type/delete.md)
- [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type)
