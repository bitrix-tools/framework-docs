---
title: AccessRoleRelationTable — ORM-класс связей ролей
description: Абстрактный класс Bitrix\Main\Access\Role\AccessRoleRelationTable — основа ORM-класса связей ролей в подсистеме прав. Каждая запись связывает роль с кодом доступа пользователя, отдела или группы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Role`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AccessRoleRelationTable` — основа ORM-класса, который хранит, кому назначена роль подсистемы прав. Каждая запись связывает роль с [кодом доступа](../../access-code/index.md), например `U1` — пользователь, `DR15` — отдел с подотделами. Модуль объявляет наследника и задает в нем имя таблицы методом `getTableName`.

Подсистема прав на ролях обычно опирается на три ORM-класса:

- роли — наследник [AccessRoleTable](../access-role-table/index.md),
- связи ролей с кодами доступа — наследник `AccessRoleRelationTable`,
- значения прав ролей — наследник [AccessPermissionTable](../../permission/access-permission-table/index.md).

Модели пользователя находят роли по связям. Например, метод `getRoles` класса `Bitrix\Tasks\Access\Model\UserModel` выбирает записи, у которых `RELATION` входит в коды доступа из метода [UserModel::getAccessCodes](../../user/user-model/get-access-codes.md), и возвращает их `ROLE_ID`.

Класс [RoleUtil](../role-util/index.md) работает со связями через наследника модуля. Класс абстрактный, модули вызывают его методы через своих наследников. Методы класса:

- [getMembers](../role-util/get-members.md) возвращает связи роли, новые первыми,
- [updateRoleRelations](../role-util/update-role-relations.md) заменяет связи роли,
- [deleteRole](../role-util/delete-role.md) удаляет роль, ее связи и права.

Метод `updateRoleRelations` удаляет записи роли методом `deleteList` и вставляет новые одним SQL-запросом `INSERT`. Коды доступа метод берет из ключей массива. Если массив пустой, метод только удаляет старые связи. Если код не проходит проверку [AccessCode::isValid](../../access-code/is-valid.md) или запрос `INSERT` завершился ошибкой, метод выбрасывает исключение `Bitrix\Main\Access\Exception\RoleRelationSaveException`. Старые связи роли к этому моменту уже удалены.

Собственных методов у класса нет.

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор записи, первичный ключ с автоинкрементом |
| `ROLE_ID` | `IntegerField` | Идентификатор роли. Обязательное поле |
| `RELATION` | `StringField` | Код доступа, которому назначена роль, например `U1` или `DR15`. Обязательное поле |

Методы `add` и `update` не проверяют формат кода доступа в поле `RELATION`. Формат проверяет только метод [RoleUtil::updateRoleRelations](../role-util/update-role-relations.md).

## Наследники

Наследники задают имя таблицы методом `getTableName`. Наследники модулей `tasks`, `catalog` и `biconnector` также задают класс объекта записи методом `getObjectClass`. Набор полей у всех наследников базовый.

| Класс | Модуль |
| --- | --- |
| `Bitrix\Tasks\Access\Role\TasksRoleRelationTable` | `tasks` |
| `Bitrix\Catalog\Access\Role\RoleRelationTable` | `catalog` |
| `Bitrix\HumanResources\Model\Access\AccessRoleRelationTable` | `humanresources` |
| `Bitrix\Mail\Internals\Access\AccessRoleRelationTable` | `mail` |
| `Bitrix\Note\Internal\Model\Access\RoleRelationTable` | `note` |
| `Bitrix\Bizproc\Internal\Model\RoleRelationTable` | `bizproc` |
| `Bitrix\BIConnector\Access\Role\RoleRelationTable` | `biconnector` |
| `Bitrix\Sender\Access\Role\RoleRelationTable` | `sender` |

## Пример

**Пример.** Код объявляет наследника с рабочей таблицей и назначает роль `1` группе `G2`, роль `2` пользователю `U1`, роль `3` отделу `DR15`. Затем код находит роли по кодам доступа `U1` и `G2`. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Access\Role\AccessRoleRelationTable;
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoRoleRelationTable extends AccessRoleRelationTable
{
    public static function getTableName()
    {
        return 'demo_api_access_role_relation';
    }
}

DemoRoleRelationTable::getEntity()->createDbTable();

try
{
    foreach ([1 => 'G2', 2 => 'U1', 3 => 'DR15'] as $roleId => $relation)
    {
        DemoRoleRelationTable::add(['ROLE_ID' => $roleId, 'RELATION' => $relation]);
    }

    $rows =
        DemoRoleRelationTable::query()
            ->addSelect('ROLE_ID')
            ->whereIn('RELATION', ['U1', 'G2'])
            ->addOrder('ROLE_ID')
            ->fetchAll()
    ;

    echo implode(', ', array_column($rows, 'ROLE_ID'));
}
finally
{
    Application::getConnection()->dropTable(DemoRoleRelationTable::getTableName());
}
```

Код выведет `1, 2`. Роль `3` назначена отделу `DR15`, которого нет среди переданных кодов, поэтому в выборку не попала.

## Наследование

Класс наследует [Bitrix\Main\Access\Entity\DataManager](../../entity/data-manager/index.md), а тот — [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md).

### Унаследованные методы

- Методы выборки [getList](../../../orm/data/data-manager/get-list.md), [getById](../../../orm/data/data-manager/get-by-id.md), [getRow](../../../orm/data/data-manager/get-row.md), [query](../../../orm/data/data-manager/query.md) и методы записи [add](../../../orm/data/data-manager/add.md), [update](../../../orm/data/data-manager/update.md), [delete](../../../orm/data/data-manager/delete.md) работают как в классе [DataManager](../../../orm/data/data-manager/index.md).
- Метод `deleteList` класса [Bitrix\Main\Access\Entity\DataManager](../../entity/data-manager/index.md) удаляет записи по фильтру ORM одним запросом `DELETE`. Метод не отправляет события ORM.

## Смотрите также

- [DataManager](../../../orm/data/data-manager/index.md)
- [AccessCode](../../access-code/index.md)
- [AccessRoleTable](../access-role-table/index.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
- [UserModel::getRoles](../../user/user-model/get-roles.md)
- [UserModel::getAccessCodes](../../user/user-model/get-access-codes.md)
- [RoleUtil](../role-util/index.md)
