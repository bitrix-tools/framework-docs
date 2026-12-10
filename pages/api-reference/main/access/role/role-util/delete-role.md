---
title: Удалить роль RoleUtil::deleteRole
description: Метод RoleUtil::deleteRole удаляет роль, ее связи с кодами доступа и права роли.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoleUtil::deleteRole` удаляет роль, ее связи с кодами доступа и права роли.

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public function deleteRole()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если объект создан с идентификатором `0`, метод ничего не делает.
- Метод удаляет роль методом `delete` ORM-класса ролей — наследника [AccessRoleTable](../access-role-table/index.md), поэтому события ORM этого класса срабатывают. Связи и права метод удаляет методом `deleteList`, который события ORM не отправляет и кеш не очищает.
- Метод не проверяет результат `delete`. Если обработчик события запретил удаление, роль останется, а ее связи и права метод все равно удалит.
- Метод не сообщает, существовала ли роль.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код создает роль со связью и правом, удаляет ее и выводит число оставшихся записей в каждой таблице:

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
    $role->updateRoleRelations(['U1' => true]);
    $role->updatePermissions(['1' => 1]);
    $role->deleteRole();

    echo DemoRoleTable::getCount() . ' '
        . DemoRoleRelationTable::getCount() . ' '
        . DemoPermissionTable::getCount();
}
finally
{
    foreach ($tables as $table)
    {
        Application::getConnection()->dropTable($table::getTableName());
    }
}
```

Код выведет `0 0 0`.

## Смотрите также

- [RoleUtil::createRole](create-role.md)
- [AccessRoleTable](../access-role-table/index.md)
- [RoleUtil](index.md)
