---
title: AccessRoleTable — ORM-класс ролей
description: Абстрактный класс Bitrix\Main\Access\Role\AccessRoleTable — основа ORM-класса ролей в подсистеме прав. Каждая запись хранит идентификатор и название роли.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Role`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AccessRoleTable` — основа ORM-класса ролей подсистемы прав модуля. Каждая запись — одна роль с идентификатором и названием. Модуль объявляет наследника и задает в нем имя таблицы методом `getTableName`.

Подсистема прав на ролях обычно опирается на три ORM-класса:

- роли — наследник `AccessRoleTable`,
- связи ролей с кодами доступа — наследник [AccessRoleRelationTable](../access-role-relation-table/index.md),
- значения прав ролей — наследник [AccessPermissionTable](../../permission/access-permission-table/index.md).

Класс [RoleUtil](../role-util/index.md) работает с ролями через наследника модуля. Класс абстрактный, модули вызывают его методы через своих наследников. Методы класса:

- [getRoles](../role-util/get-roles.md) возвращает все роли,
- [createRole](../role-util/create-role.md) создает роль,
- [updateTitle](../role-util/update-title.md) изменяет название роли,
- [deleteRole](../role-util/delete-role.md) удаляет роль, ее связи и права.

Класс задает только поля методом `getMap`. Новых методов сверх методов ORM-класса у него нет.

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор роли, первичный ключ с автоинкрементом |
| `NAME` | `StringField` | Название роли. Обязательное поле. Пустая строка не проходит проверку |

Поле `NAME` может хранить код языковой фразы вместо текста. Например, так хранит названия системных ролей модуль `tasks`. Метод [getRoleName](../role-dictionary/get-role-name.md) [словаря ролей](../role-dictionary/index.md) модуля возвращает текст на языке интерфейса.

## Наследники

Наследники задают имя таблицы методом `getTableName`. Наследники модулей `tasks`, `catalog` и `biconnector` также задают класс объекта записи методом `getObjectClass`, а `biconnector` — еще и класс коллекции методом `getCollectionClass`. Классы модулей `bizproc`, `note` и `biconnector` объявлены как `final`.

| Класс | Модуль | Отличия от базового класса |
| --- | --- | --- |
| `Bitrix\Tasks\Access\Role\TasksRoleTable` | `tasks` | — |
| `Bitrix\Catalog\Access\Role\RoleTable` | `catalog` | — |
| `Bitrix\HumanResources\Model\Access\AccessRoleTable` | `humanresources` | Переопределяет метод `getMap` и добавляет необязательное поле `CATEGORY` со значениями `DEPARTMENT` и `TEAM`. Подключает трейт `Bitrix\Main\ORM\Data\Internal\DeleteByFilterTrait` с методом `deleteByFilter` |
| `Bitrix\Mail\Internals\Access\AccessRoleTable` | `mail` | — |
| `Bitrix\Note\Internal\Model\Access\RoleTable` | `note` | — |
| `Bitrix\Bizproc\Internal\Model\RoleTable` | `bizproc` | — |
| `Bitrix\BIConnector\Access\Role\RoleTable` | `biconnector` | — |

Модуль `sender` хранит роли в классе `Bitrix\Sender\Access\Role\RoleTable`, который не наследует `AccessRoleTable`. Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md) и, кроме `ID` и `NAME`, содержит обязательное поле `DEAL_CATEGORY_ID` и поле `XML_ID`. Наследник `RoleUtil` модуля `sender` использует его как ORM-класс ролей. Методы `getRoles`, `updateTitle` и `deleteRole` с ним работают, а `createRole` выбрасывает исключение, потому что не заполняет `DEAL_CATEGORY_ID`.

## Пример

**Пример.** Код объявляет наследника с рабочей таблицей и создает роль `Editors`. Затем код пробует создать роль с пустым названием. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Access\Role\AccessRoleTable;
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoRoleTable extends AccessRoleTable
{
    public static function getTableName()
    {
        return 'demo_api_access_role';
    }
}

DemoRoleTable::getEntity()->createDbTable();

try
{
    $result = DemoRoleTable::add(['NAME' => 'Editors']);
    $role = DemoRoleTable::getById($result->getId())->fetch();

    echo $role['ID'] . ' ' . $role['NAME'] . "\n";

    $emptyResult = DemoRoleTable::add(['NAME' => '']);

    var_export($emptyResult->isSuccess());
}
finally
{
    Application::getConnection()->dropTable(DemoRoleTable::getTableName());
}
```

Код выведет:

```text
1 Editors
false
```

Поле `NAME` обязательное, поэтому роль с пустым названием не сохранилась.

## Наследование

Класс наследует [Bitrix\Main\Access\Entity\DataManager](../../entity/data-manager/index.md), а тот — [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md).

### Унаследованные методы

- Методы выборки [getList](../../../orm/data/data-manager/get-list.md), [getById](../../../orm/data/data-manager/get-by-id.md), [getRow](../../../orm/data/data-manager/get-row.md), [query](../../../orm/data/data-manager/query.md) и методы записи [add](../../../orm/data/data-manager/add.md), [update](../../../orm/data/data-manager/update.md), [delete](../../../orm/data/data-manager/delete.md) работают как в классе [DataManager](../../../orm/data/data-manager/index.md).
- Метод `deleteList` класса [Bitrix\Main\Access\Entity\DataManager](../../entity/data-manager/index.md) удаляет записи по фильтру ORM одним запросом `DELETE`. Метод не отправляет события ORM.

## Смотрите также

- [DataManager](../../../orm/data/data-manager/index.md)
- [RoleUtil](../role-util/index.md)
- [AccessRoleRelationTable](../access-role-relation-table/index.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
- [RoleDictionary](../role-dictionary/index.md)
- [UserModel::getRoles](../../user/user-model/get-roles.md)
