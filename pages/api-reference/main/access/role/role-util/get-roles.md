---
title: Получить все роли RoleUtil::getRoles
description: Статический метод RoleUtil::getRoles возвращает все роли подсистемы прав модуля — записи ORM-класса ролей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `RoleUtil::getRoles` возвращает все роли подсистемы прав модуля. Метод читает все записи ORM-класса ролей, который задает наследник.

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public static function getRoles()
```

## Возвращаемое значение

Метод возвращает массив записей. Каждая запись — массив полей ORM-класса ролей, у базового [AccessRoleTable](../access-role-table/index.md) это `ID` и `NAME`.

## Особенности

- Метод не задает фильтр и сортировку. Порядок записей определяет база данных.
- Вызывайте метод у наследника, потому что у класса `RoleUtil` метод `getRoleTableClass` абстрактный.
- Метод возвращает название роли так, как оно хранится в таблице. Например, модуль `tasks` хранит в поле `NAME` системных ролей код языковой фразы. Метод [getRoleName](../role-dictionary/get-role-name.md) [словаря ролей](../role-dictionary/index.md) модуля возвращает текст на языке интерфейса.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код создает две роли и выводит их названия по алфавиту:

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
    DemoRoleUtil::createRole('Viewers');
    DemoRoleUtil::createRole('Editors');

    $names = array_column(DemoRoleUtil::getRoles(), 'NAME');
    sort($names);
    echo implode(', ', $names);
}
finally
{
    foreach ($tables as $table)
    {
        Application::getConnection()->dropTable($table::getTableName());
    }
}
```

Код выведет `Editors, Viewers`.

## Смотрите также

- [RoleUtil::createRole](create-role.md)
- [AccessRoleTable](../access-role-table/index.md)
- [RoleDictionary::getRoleName](../role-dictionary/get-role-name.md)
- [RoleUtil](index.md)
