---
title: Заменить права роли RoleUtil::updatePermissions
description: Метод RoleUtil::updatePermissions заменяет все права роли переданным набором. Метод удаляет старые права и вставляет новые одним SQL-запросом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoleUtil::updatePermissions` заменяет все права роли переданным набором. Метод удаляет старые записи прав роли методом `deleteList` и вставляет новые одним SQL-запросом `INSERT` в таблицу ORM-класса прав.

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleUtil`:

```php
public function updatePermissions(array $permissions)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissions\* | `array` | Задает права роли. Ключ — идентификатор права, например `1` или `1.2`. Значение элемента — значение права, например `1` — разрешено, `0` — запрещено |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\RoleNotFoundException` | Роли с идентификатором, переданным в конструктор, нет. Метод выбрасывает то же исключение, если набор прав не прошел проверку |
| `Bitrix\Main\Access\Exception\PermissionSaveException` | Запрос `INSERT` завершился ошибкой, например значение права — `null`. Старые права роли к этому моменту уже удалены |

## Особенности

- Метод проверяет методом [PermissionDictionary::recursiveValidatePermission](../../permission/permission-dictionary/recursive-validate-permission.md) только первое право в массиве. Если его значение не равно `0`, родительские права должны быть в массиве со значением, отличным от `0`. Остальные права метод не проверяет.
- Пустой массив удаляет все права роли.
- Метод приводит значения к целому числу, кроме `null`, и обрезает пробелы по краям идентификаторов. Проверка набора идет до обрезки.
- Метод пишет в таблицу напрямую, поэтому проверка [AccessPermissionTable::checkFields](../../permission/access-permission-table/check-fields.md) не выполняется и дочерние права автоматически не запрещаются.
- Метод не очищает кеш ORM-класса прав. Наследник модуля `humanresources` переопределяет метод и очищает кеш после вызова базового метода.

## Примеры

**Пример.** Код объявляет наследника `RoleUtil` и три ORM-класса с рабочими таблицами — для ролей, связей ролей и прав ролей. Блок `finally` удаляет таблицы. Код сохраняет набор, где первое право запрещено, а дочернее разрешено, затем пробует сохранить дочернее право без родителя:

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
    $role = new DemoRoleUtil($roleId);

    $role->updatePermissions(['1' => 0, '1.2' => 1]);
    echo count($role->getPermissions()) . "\n";

    try
    {
        $role->updatePermissions(['1.2' => 1]);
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
2
Bitrix\Main\Access\Exception\RoleNotFoundException
```

Первый набор прошел проверку, потому что первое право `1` запрещено, а право `1.2` метод не проверил. Во втором наборе у права `1.2` нет родителя `1`.

## Смотрите также

- [RoleUtil::getPermissions](get-permissions.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
