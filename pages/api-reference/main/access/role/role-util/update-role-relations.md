---
title: Заменить связи роли RoleUtil::updateRoleRelations
description: Метод RoleUtil::updateRoleRelations заменяет связи роли с кодами доступа. Метод удаляет старые связи и вставляет новые одним SQL-запросом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoleUtil::updateRoleRelations` заменяет связи роли с кодами доступа и так назначает роль пользователям, отделам и группам. Метод удаляет старые связи роли методом `deleteList` и вставляет новые одним SQL-запросом `INSERT` в таблицу ORM-класса связей — наследника [AccessRoleRelationTable](../access-role-relation-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public function updateRoleRelations(array $roleRelations)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| roleRelations\* | `array` | Задает коды доступа в ключах массива, например `['U1' => true, 'DR15' => true]`. Метод не использует значения массива |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\RoleRelationSaveException` | Код доступа не прошел проверку [AccessCode::isValid](../../access-code/is-valid.md) или запрос `INSERT` завершился ошибкой. Старые связи роли к этому моменту уже удалены |

## Особенности

- Метод удаляет старые связи до проверки кодов. Если код неверный, роль остается без связей.
- Пустой массив удаляет все связи роли.
- Метод не проверяет, что роль существует.
- Метод проверяет код до обрезки пробелов, поэтому код с пробелами по краям не пройдет проверку.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код назначает роль двум кодам доступа, затем передает набор с неверным кодом и выводит число связей:

```php
<?php
use Bitrix\Main\Access\Exception\RoleRelationSaveException;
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
    echo DemoRoleRelationTable::getCount(['=ROLE_ID' => $roleId]) . "\n";

    try
    {
        $role->updateRoleRelations(['U1' => true, 'bad code' => true]);
    }
    catch (RoleRelationSaveException $exception)
    {
        echo get_class($exception) . "\n";
    }
    echo DemoRoleRelationTable::getCount(['=ROLE_ID' => $roleId]);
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
2
Bitrix\Main\Access\Exception\RoleRelationSaveException
0
```

## Смотрите также

- [RoleUtil::getMembers](get-members.md)
- [AccessRoleRelationTable](../access-role-relation-table/index.md)
- [AccessCode::isValid](../../access-code/is-valid.md)
