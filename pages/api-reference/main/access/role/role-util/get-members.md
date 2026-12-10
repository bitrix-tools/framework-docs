---
title: Получить связи роли RoleUtil::getMembers
description: Метод RoleUtil::getMembers возвращает связи роли с кодами доступа — записи ORM-класса связей ролей, новые первыми.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoleUtil::getMembers` возвращает связи роли с кодами доступа, то есть показывает, кому назначена роль. Метод читает записи ORM-класса связей ролей — наследника [AccessRoleRelationTable](../access-role-relation-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public function getMembers(int $limit = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| limit | `int` | Задает наибольшее число записей. Значение `0` — без ограничения. По умолчанию — `0` |

## Возвращаемое значение

Метод возвращает объект результата выборки `Bitrix\Main\ORM\Query\Result`. Записи содержат поля `ID`, `ROLE_ID` и `RELATION`. В поле `RELATION` — код доступа, например `U1`.

## Особенности

- Метод сортирует записи по убыванию `ID`, поэтому связи, добавленные последними, идут первыми.
- Метод не проверяет, что роль существует. Для несуществующей роли результат пустой.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код назначает роль трем кодам доступа и выводит две последние связи:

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
    $role->updateRoleRelations(['U1' => true, 'G2' => true, 'DR15' => true]);

    $codes = [];
    foreach ($role->getMembers(2) as $member)
    {
        $codes[] = $member['RELATION'];
    }
    echo implode(', ', $codes);
}
finally
{
    foreach ($tables as $table)
    {
        Application::getConnection()->dropTable($table::getTableName());
    }
}
```

Код выведет `DR15, G2`.

## Смотрите также

- [RoleUtil::updateRoleRelations](update-role-relations.md)
- [AccessRoleRelationTable](../access-role-relation-table/index.md)
- [AccessCode](../../access-code/index.md)
