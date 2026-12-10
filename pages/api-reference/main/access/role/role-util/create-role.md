---
title: Создать роль RoleUtil::createRole
description: Статический метод RoleUtil::createRole создает роль с названием и возвращает ее идентификатор. Если запись не сохранилась, метод выбрасывает RoleSaveException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `RoleUtil::createRole` создает роль с указанным названием и возвращает ее идентификатор. Метод добавляет запись методом `add` ORM-класса ролей — наследника [AccessRoleTable](../access-role-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public static function createRole(string $title): int
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Задает название роли |

## Возвращаемое значение

Метод возвращает идентификатор новой роли.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\RoleSaveException` | Метод `add` вернул ошибку. Например, `title` — пустая строка, а поле `NAME` обязательное |

## Особенности

- Новая роль не назначена никому и не имеет прав. Назначьте ее методом [updateRoleRelations](update-role-relations.md) и задайте права методом [updatePermissions](update-permissions.md).
- Метод не проверяет, есть ли роль с таким названием.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код создает роль и пробует создать роль с пустым названием:

```php
<?php
use Bitrix\Main\Access\Exception\RoleSaveException;
use Bitrix\Main\Access\Permission\AccessPermissionTable;
use Bitrix\Main\Access\Role\AccessRoleRelationTable;
use Bitrix\Main\Access\Role\AccessRoleTable;
use Bitrix\Main\Access\Role\RoleUtil;
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Рабочие таблицы и наследник RoleUtil для примера
class DemoRoleTable extends AccessRoleTable
{
    public static function getTableName()
    {
        return 'demo_api_access_role';
    }
}

class DemoRoleRelationTable extends AccessRoleRelationTable
{
    public static function getTableName()
    {
        return 'demo_api_access_role_relation';
    }
}

class DemoPermissionTable extends AccessPermissionTable
{
    public static function getTableName()
    {
        return 'demo_api_access_permission';
    }
}

class DemoRoleUtil extends RoleUtil
{
    protected static function getRoleTableClass(): string
    {
        return DemoRoleTable::class;
    }

    protected static function getRoleRelationTableClass(): string
    {
        return DemoRoleRelationTable::class;
    }

    protected static function getPermissionTableClass(): string
    {
        return DemoPermissionTable::class;
    }

    protected static function getRoleDictionaryClass(): ?string
    {
        return null;
    }
}

$tables = [DemoRoleTable::class, DemoRoleRelationTable::class, DemoPermissionTable::class];
foreach ($tables as $table)
{
    $table::getEntity()->createDbTable();
}

try
{
    // Работа с ролью
    echo DemoRoleUtil::createRole('Editors') . "\n";

    try
    {
        DemoRoleUtil::createRole('');
    }
    catch (RoleSaveException $exception)
    {
        echo get_class($exception);
    }
}
finally
{
    foreach ($tables as $table)
    {
        Application::getConnection()->dropTable($table::getTableName());
    }
}
```

Код выведет:

```text
1
Bitrix\Main\Access\Exception\RoleSaveException
```

## Смотрите также

- [RoleUtil::getRoles](get-roles.md)
- [RoleUtil::deleteRole](delete-role.md)
- [AccessRoleTable](../access-role-table/index.md)
