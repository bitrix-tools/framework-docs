---
title: Получить права роли RoleUtil::getPermissions
description: Метод RoleUtil::getPermissions возвращает права роли — массив, где ключ — идентификатор права, а значение — значение права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoleUtil::getPermissions` возвращает права роли из ORM-класса прав — наследника [AccessPermissionTable](../../permission/access-permission-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public function getPermissions(): array
```

## Возвращаемое значение

Метод возвращает массив `идентификатор права => значение`. Метод берет значение из поля `VALUE` без приведения типа, поэтому значение может прийти строкой, например `'1'`. Если у роли нет прав, метод возвращает пустой массив.

## Особенности

- PHP превращает идентификаторы прав вида `1` в целочисленные ключи массива.
- Наследник модуля `catalog` переопределяет метод. Его версия возвращает список записей с ключами `PERMISSION_ID` и `VALUE`.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код сохраняет два права роли и выводит их:

```php
<?php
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
    $roleId = DemoRoleUtil::createRole('Editors');

    $role = new DemoRoleUtil($roleId);
    $role->updatePermissions(['1' => 1, '1.2' => 0]);

    $permissions = $role->getPermissions();
    ksort($permissions, SORT_STRING);
    foreach ($permissions as $permissionId => $value)
    {
        echo $permissionId . '=' . $value . "\n";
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
1=1
1.2=0
```

## Смотрите также

- [RoleUtil::updatePermissions](update-permissions.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
