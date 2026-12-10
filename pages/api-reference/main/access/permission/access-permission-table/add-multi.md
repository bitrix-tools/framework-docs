---
title: Добавить несколько прав ролей AccessPermissionTable::addMulti
description: Метод AccessPermissionTable::addMulti не поддерживается и всегда выбрасывает исключение NotSupportedException. Записи прав ролей добавляют по одной методом add.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessPermissionTable::addMulti` не поддерживается. Он переопределяет метод [DataManager::addMulti](../../../orm/data/data-manager/add-multi.md) и всегда выбрасывает исключение. Добавляйте записи прав ролей по одной методом [add](../../../orm/data/data-manager/add.md). Тогда для каждой записи сработают проверка [checkFields](check-fields.md) и обработчик `onAfterAdd`, который запрещает дочерние права. Запись со значением `VALUE = 0` метод `add` не добавит — подробнее на странице [checkFields](check-fields.md).

Сигнатура метода в классе `Bitrix\Main\Access\Permission\AccessPermissionTable`:

```php
public static function addMulti($rows, $ignoreEvents = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rows\* | `array[]` | Задает записи. Метод не использует параметр |
| ignoreEvents | `bool` | Значение `true` отключает события ORM в родительском методе. Метод не использует параметр. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов в родительском методе. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод не возвращает значение, потому что всегда выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | При любом вызове. Сообщение исключения пустое |

## Примеры

**Пример.** Код вызывает `addMulti` и выводит класс исключения. Затем функция `addPermissions` добавляет те же записи по одной и останавливается на первой ошибке. Код объявляет наследника с рабочей таблицей, блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Access\Permission\AccessPermissionTable;
use Bitrix\Main\Access\Permission\PermissionDictionary;
use Bitrix\Main\Application;
use Bitrix\Main\NotSupportedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionTable extends AccessPermissionTable
{
    public static function getTableName()
    {
        return 'demo_api_access_permission';
    }
}

function addPermissions(string $tableClass, array $rows): int
{
    $added = 0;
    foreach ($rows as $row)
    {
        if (!$tableClass::add($row)->isSuccess())
        {
            break;
        }
        $added++;
    }

    return $added;
}

$rows = [
    ['ROLE_ID' => 1, 'PERMISSION_ID' => '1', 'VALUE' => PermissionDictionary::VALUE_YES],
    ['ROLE_ID' => 1, 'PERMISSION_ID' => '1.2', 'VALUE' => PermissionDictionary::VALUE_YES],
];

DemoPermissionTable::getEntity()->createDbTable();

try
{
    try
    {
        DemoPermissionTable::addMulti($rows);
    }
    catch (NotSupportedException $exception)
    {
        echo get_class($exception) . "\n";
    }

    echo addPermissions(DemoPermissionTable::class, $rows);
}
finally
{
    Application::getConnection()->dropTable(DemoPermissionTable::getTableName());
}
```

Код выведет:

```text
Bitrix\Main\NotSupportedException
2
```

## Смотрите также

- [AccessPermissionTable](index.md)
- [AccessPermissionTable::updateMulti](update-multi.md)
- [AccessPermissionTable::checkFields](check-fields.md)
- [DataManager::addMulti](../../../orm/data/data-manager/add-multi.md)
