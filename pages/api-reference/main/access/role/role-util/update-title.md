---
title: Изменить название роли RoleUtil::updateTitle
description: Метод RoleUtil::updateTitle изменяет название роли. Если роли нет или запись не сохранилась, метод выбрасывает RoleNotFoundException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoleUtil::updateTitle` изменяет название роли. Метод загружает объект роли из ORM-класса ролей — наследника [AccessRoleTable](../access-role-table/index.md), задает новое значение поля `NAME` и сохраняет объект.

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public function updateTitle(string $title)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Задает новое название роли |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\RoleNotFoundException` | Роли с идентификатором, переданным в конструктор, нет. Метод выбрасывает то же исключение, если объект роли не сохранился |

## Особенности

- Если название не изменилось, метод ничего не сохраняет.
- Если наследник задает [словарь ролей](../role-dictionary/index.md), метод сравнивает `title` еще и с переводом текущего названия, который возвращает метод [getRoleName](../role-dictionary/get-role-name.md) словаря. Если они совпадают, метод ничего не сохраняет. Поэтому у системной роли в поле `NAME` остается код языковой фразы, если передан ее перевод.
- Метод загружает объект роли один раз и хранит его в объекте `RoleUtil`.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код переименовывает роль и пробует переименовать роль, которой нет:

```php
<?php
use Bitrix\Main\Access\Exception\RoleNotFoundException;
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
    (new DemoRoleUtil($roleId))->updateTitle('Authors');
    echo DemoRoleTable::getById($roleId)->fetch()['NAME'] . "\n";

    try
    {
        (new DemoRoleUtil(999))->updateTitle('Readers');
    }
    catch (RoleNotFoundException $exception)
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
Authors
Bitrix\Main\Access\Exception\RoleNotFoundException
```

## Смотрите также

- [RoleUtil::createRole](create-role.md)
- [RoleUtil::getRoles](get-roles.md)
- [AccessRoleTable](../access-role-table/index.md)
- [RoleDictionary::getRoleName](../role-dictionary/get-role-name.md)
