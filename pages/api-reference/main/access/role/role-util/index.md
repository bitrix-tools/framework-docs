---
title: RoleUtil — управление ролями подсистемы прав
description: Абстрактный класс Bitrix\Main\Access\Role\RoleUtil управляет ролями подсистемы прав модуля. Создает и удаляет роли, переименовывает их, назначает роли пользователям, отделам и группам и сохраняет права роли.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Role`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RoleUtil` управляет ролями подсистемы прав модуля. Через него модуль создает и удаляет роли, переименовывает их, назначает роли пользователям, отделам и группам и сохраняет права роли. Так работают страницы настройки прав модулей `tasks`, `catalog` и других.

Класс абстрактный. Модуль объявляет наследника и задает в нем ORM-классы ролей, связей и прав, как описано в разделе [Как написать наследника](#extend). Статические методы [getRoles](get-roles.md) и [createRole](create-role.md) работают со списком ролей, остальные методы — с одной ролью.

Методы [deleteRole](delete-role.md), [updatePermissions](update-permissions.md) и [updateRoleRelations](update-role-relations.md) обходят проверки и события ORM-классов прав и связей. Старые записи они удаляют методом `deleteList`, а `updatePermissions` и `updateRoleRelations` вставляют новые одним SQL-запросом `INSERT`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getRoles](get-roles.md) | Возвращает все роли подсистемы. Статический метод | |
| [createRole](create-role.md) | Создает роль и возвращает ее идентификатор. Статический метод | |
| [getMembers](get-members.md) | Возвращает связи роли с кодами доступа | |
| [deleteRole](delete-role.md) | Удаляет роль, ее связи и права | |
| [updateTitle](update-title.md) | Изменяет название роли | |
| [getPermissions](get-permissions.md) | Возвращает права роли | |
| [updatePermissions](update-permissions.md) | Заменяет права роли | |
| [updateRoleRelations](update-role-relations.md) | Заменяет связи роли с кодами доступа | |

Методы одной роли вызывайте у объекта наследника. Конструктор принимает идентификатор роли и не проверяет, что роль существует:

```php
public function __construct(int $roleId)
```

Например, `new \Bitrix\Tasks\Access\Role\RoleUtil(5)` создает объект для роли `5` модуля `tasks`.

## Как написать наследника {#extend}

Наследник задает четыре защищенных статических метода. Методы `RoleUtil` обращаются к полям ORM-классов по имени, поэтому классы должны содержать указанные поля.

| Метод наследника | Что возвращает |
| --- | --- |
| `abstract protected static function getRoleTableClass(): string` | Имя ORM-класса ролей с полями `ID` и `NAME`, например наследника [AccessRoleTable](../access-role-table/index.md) |
| `abstract protected static function getRoleRelationTableClass(): string` | Имя ORM-класса связей ролей — наследника [AccessRoleRelationTable](../access-role-relation-table/index.md) с полями `ROLE_ID` и `RELATION` |
| `abstract protected static function getPermissionTableClass(): string` | Имя ORM-класса прав ролей — наследника [AccessPermissionTable](../../permission/access-permission-table/index.md) с полями `ROLE_ID`, `PERMISSION_ID` и `VALUE` |
| `abstract protected static function getRoleDictionaryClass(): ?string` | Имя класса словаря ролей или `null`. Словарь — класс [RoleDictionary](../role-dictionary/index.md) или его наследник. Метод словаря [getRoleName](../role-dictionary/get-role-name.md) переводит системное название роли в текст на языке интерфейса |

## Исключения

Классы исключений находятся в пространстве имен `Bitrix\Main\Access\Exception` и наследуют `AccessException`. Сообщения исключений пустые. Ошибки SQL-запроса `DELETE` в методе `deleteList` методы не перехватывают.

| Исключение | Какие методы выбрасывают |
| --- | --- |
| `RoleSaveException` | [createRole](create-role.md) |
| `RoleNotFoundException` | [updateTitle](update-title.md), [updatePermissions](update-permissions.md) |
| `PermissionSaveException` | [updatePermissions](update-permissions.md) |
| `RoleRelationSaveException` | [updateRoleRelations](update-role-relations.md) |

## Наследники

| Класс | Модуль | Отличия от базового класса |
| --- | --- | --- |
| `Bitrix\Tasks\Access\Role\RoleUtil` | `tasks` | — |
| `Bitrix\Catalog\Access\Role\RoleUtil` | `catalog` | Переопределяет метод [getPermissions](get-permissions.md), который возвращает список записей с ключами `PERMISSION_ID` и `VALUE`. Добавляет статический метод `insertPermissions` |
| `Bitrix\HumanResources\Access\Role\RoleUtil` | `humanresources` | Переопределяет методы [updatePermissions](update-permissions.md) и [updateRoleRelations](update-role-relations.md) и после вызова базового метода очищает кеш ORM-классов, в том числе при исключении. Добавляет статические методы `getDefaultMap`, `getDefaultTeamMap`, `insertPermissions` |
| `Bitrix\Mail\Access\Role\RoleUtil` | `mail` | Добавляет статический метод `getDefaultMap` |
| `Bitrix\Sender\Access\Role\RoleUtil` | `sender` | Добавляет статические методы `preparedRoleMap`, `buildInsertPermissionQuery`, `insertPermissions`, `getLocalizedName`. Словарь ролей — базовый [RoleDictionary](../role-dictionary/index.md) |
| `Bitrix\Note\Internal\Access\Role\RoleUtil` | `note` | Добавляет статический метод `insertPermissions` |
| `Bitrix\Bizproc\Internal\Access\Role\RoleUtil` | `bizproc` | — |
| `Bitrix\BIConnector\Access\Role\RoleUtil` | `biconnector` | Добавляет статические методы `insertPermissions`, `getDashboardPermissions` |

## Пример

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код создает роль, назначает ее пользователю `U1` и группе `G2`, сохраняет два права и выводит права роли:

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
    $role->updateRoleRelations(['U1' => true, 'G2' => true]);
    $role->updatePermissions(['1' => 1, '1.2' => 1]);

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
1.2=1
```

## Смотрите также

- [AccessRoleTable](../access-role-table/index.md)
- [AccessRoleRelationTable](../access-role-relation-table/index.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
- [RoleDictionary](../role-dictionary/index.md)
- [AccessCode](../../access-code/index.md)
- [UserModel::getRoles](../../user/user-model/get-roles.md)
