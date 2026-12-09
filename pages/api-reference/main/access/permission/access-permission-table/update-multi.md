---
title: Изменить несколько прав ролей AccessPermissionTable::updateMulti
description: Метод AccessPermissionTable::updateMulti не поддерживается и всегда выбрасывает исключение NotSupportedException. Записи прав ролей изменяют по одной методом update.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessPermissionTable::updateMulti` не поддерживается. Он переопределяет метод [DataManager::updateMulti](../../../orm/data/data-manager/update-multi.md) и всегда выбрасывает исключение. Изменяйте записи прав ролей по одной методом [update](../../../orm/data/data-manager/update.md). Тогда для каждой записи сработают проверка [checkFields](check-fields.md) и обработчик `onAfterUpdate`, который запрещает дочерние права.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\AccessPermissionTable`:

```php
public static function updateMulti($primaries, $data, $ignoreEvents = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primaries\* | `array` | Задает первичные ключи записей. Метод не использует параметр |
| data\* | `array` | Задает значения полей для всех записей. Метод не использует параметр |
| ignoreEvents | `bool` | Значение `true` отключает события ORM в родительском методе. Метод не использует параметр. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов в родительском методе. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод не возвращает значение, потому что всегда выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | При любом вызове. Сообщение исключения пустое |

## Примеры

**Пример.** Код вызывает `updateMulti` и выводит класс исключения. Затем функция `setPermissionsValue` записывает одно значение в записи по одной и останавливается на первой ошибке. Записывайте значения от родительских прав к дочерним. Код объявляет наследника с рабочей таблицей, добавляет два права и запрещает оба. Блок `finally` удаляет таблицу:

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

function setPermissionsValue(string $tableClass, array $ids, int $value): int
{
    $updated = 0;
    foreach ($ids as $id)
    {
        if (!$tableClass::update($id, ['VALUE' => $value])->isSuccess())
        {
            break;
        }
        $updated++;
    }

    return $updated;
}

DemoPermissionTable::getEntity()->createDbTable();

try
{
    $ids = [];
    foreach (['1', '2'] as $permissionId)
    {
        $ids[] = DemoPermissionTable::add([
            'ROLE_ID' => 1,
            'PERMISSION_ID' => $permissionId,
            'VALUE' => PermissionDictionary::VALUE_YES,
        ])->getId();
    }

    try
    {
        DemoPermissionTable::updateMulti($ids, ['VALUE' => PermissionDictionary::VALUE_NO]);
    }
    catch (NotSupportedException $exception)
    {
        echo get_class($exception) . "\n";
    }

    echo setPermissionsValue(DemoPermissionTable::class, $ids, PermissionDictionary::VALUE_NO);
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
- [AccessPermissionTable::addMulti](add-multi.md)
- [AccessPermissionTable::checkFields](check-fields.md)
- [DataManager::updateMulti](../../../orm/data/data-manager/update-multi.md)
