---
title: AccessPermissionTable — ORM-класс прав ролей
description: Абстрактный класс Bitrix\Main\Access\Permission\AccessPermissionTable — основа ORM-класса прав ролей в подсистеме прав. Хранит значения прав ролей, не дает разрешить право при запрещенном родителе и запрещает дочерние права при запрете родителя.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Permission`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AccessPermissionTable` — основа ORM-класса, который хранит права ролей подсистемы прав. Каждая запись — значение одного права для одной роли. Модуль объявляет наследника и задает в нем имя таблицы методом `getTableName`. Так устроены таблицы прав модулей `tasks`, `catalog`, `mail`, `sign` и других.

Права образуют дерево. Идентификатор дочернего права начинается с идентификатора родителя и точки: право `1.2` — дочернее к праву `1`. При записи через методы ORM класс следит, чтобы дочернее право не было разрешено при запрещенном родителе:

- метод [checkFields](check-fields.md) не дает разрешить право, если у той же роли запрещено непосредственно родительское право,
- обработчики `onAfterAdd` и `onAfterUpdate` запрещают все дочерние права роли на всех уровнях, если новое значение права отличается от `1`.

Методы [addMulti](add-multi.md) и [updateMulti](update-multi.md) не поддерживаются и выбрасывают исключение. Добавляйте и изменяйте записи по одной методами `add` и `update`.

Метод [updatePermissions](../../role/role-util/update-permissions.md) класса [RoleUtil](../../role/role-util/index.md) сохраняет права роли целиком. Класс абстрактный, модули вызывают метод через своих наследников. Метод удаляет записи роли методом `deleteList` и вставляет новые одним SQL-запросом `INSERT`. Проверки и обработчики событий `AccessPermissionTable` при этом не работают. Связи ролей с кодами доступа класс `RoleUtil` хранит в наследнике [AccessRoleRelationTable](../../role/access-role-relation-table/index.md), роли — в наследнике [AccessRoleTable](../../role/access-role-table/index.md).

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор записи, первичный ключ с автоинкрементом |
| `ROLE_ID` | `IntegerField` | Идентификатор роли. Обязательное поле |
| `PERMISSION_ID` | `StringField` | Идентификатор права, например `1` или `1.2`. Уровни дерева разделяет точка — константа `PermissionDictionary::DELIMITER`. Обязательное поле |
| `VALUE` | `IntegerField` | Значение права. Константа `PermissionDictionary::VALUE_YES` (`1`) — разрешено, `PermissionDictionary::VALUE_NO` (`0`) — запрещено. Обязательное поле |

Константы объявлены в классе [Bitrix\Main\Access\Permission\PermissionDictionary](../permission-dictionary/index.md).

Наследник может переопределить метод `getMap` и задать свой набор полей. Базовые защищенные методы `validateRow` и `updateChildPermission` ищут записи по полю `ROLE_ID`:

- `validateRow` проверяет родительское право. Метод [checkFields](check-fields.md) вызывает его через `static::`, поэтому наследник может заменить проверку своей.
- `updateChildPermission` запрещает дочерние права. Обработчики `onAfterAdd` и `onAfterUpdate` вызывают его через `self::`, поэтому всегда работает базовая версия, даже если наследник объявил свою.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [checkFields](check-fields.md) | Проверяет поля и родительское право перед добавлением и изменением записи | |
| [addMulti](add-multi.md) | Выбрасывает исключение — добавление нескольких записей не поддерживается | |
| [updateMulti](update-multi.md) | Выбрасывает исключение — изменение нескольких записей не поддерживается | |

## Наследники

| Класс | Модуль | Отличия от базового класса |
| --- | --- | --- |
| [Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable](../../../user-field/access/permission/user-field-permission-table/index.md) | `main` | Поля `ENTITY_TYPE_ID`, `USER_FIELD_ID` и `ACCESS_CODE` вместо `ROLE_ID`, свои [validateRow](../../../user-field/access/permission/user-field-permission-table/validate-row.md) и `updateChildPermission`, собственные методы [getUserFieldsAccessCodes](../../../user-field/access/permission/user-field-permission-table/get-user-fields-access-codes.md) и [saveEntityConfiguration](../../../user-field/access/permission/user-field-permission-table/save-entity-configuration.md) |
| `Bitrix\Tasks\Access\Permission\TasksPermissionTable` | `tasks` | — |
| `Bitrix\Tasks\Access\Permission\TasksProjectPermissionTable` | `tasks` | Дополнительное поле `GROUP_ID`, свои `validateRow` и `updateChildPermission` |
| `Bitrix\Tasks\Access\Permission\TasksTemplatePermissionTable` | `tasks` | Поля `TEMPLATE_ID` и `ACCESS_CODE` вместо `ROLE_ID`, свои `validateRow` и `updateChildPermission` |
| `Bitrix\Catalog\Access\Permission\PermissionTable` | `catalog` | — |
| `Bitrix\HumanResources\Model\Access\AccessPermissionTable` | `humanresources` | — |
| `Bitrix\Mail\Internals\Access\AccessPermissionTable` | `mail` | — |
| `Bitrix\Sign\Access\Permission\PermissionTable` | `sign` | Поле `VALUE` — `StringField` |
| `Bitrix\Note\Internal\Model\Access\PermissionTable` | `note` | — |
| `Bitrix\Bizproc\Internal\Model\PermissionTable` | `bizproc` | — |
| `Bitrix\BIConnector\Access\Permission\PermissionTable` | `biconnector` | Связь `ROLE` с таблицей ролей |
| `Bitrix\Sender\Access\Permission\PermissionTable` | `sender` | — |

## Пример

**Пример.** Код объявляет наследника с рабочей таблицей и разрешает роли `1` право `1` и дочернее право `1.2`. Затем код запрещает право `1` и пробует разрешить дочернее право `1.3`. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Access\Permission\AccessPermissionTable;
use Bitrix\Main\Access\Permission\PermissionDictionary;
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionTable extends AccessPermissionTable
{
    public static function getTableName()
    {
        return 'demo_api_access_permission';
    }
}

DemoPermissionTable::getEntity()->createDbTable();

try
{
    $parentId = DemoPermissionTable::add([
        'ROLE_ID' => 1,
        'PERMISSION_ID' => '1',
        'VALUE' => PermissionDictionary::VALUE_YES,
    ])->getId();
    DemoPermissionTable::add([
        'ROLE_ID' => 1,
        'PERMISSION_ID' => '1.2',
        'VALUE' => PermissionDictionary::VALUE_YES,
    ]);

    DemoPermissionTable::update($parentId, ['VALUE' => PermissionDictionary::VALUE_NO]);

    $child = DemoPermissionTable::getRow([
        'select' => ['VALUE'],
        'filter' => ['=ROLE_ID' => 1, '=PERMISSION_ID' => '1.2'],
    ]);
    echo $child['VALUE'] . "\n";

    $result = DemoPermissionTable::add([
        'ROLE_ID' => 1,
        'PERMISSION_ID' => '1.3',
        'VALUE' => PermissionDictionary::VALUE_YES,
    ]);
    var_export($result->isSuccess());
}
finally
{
    Application::getConnection()->dropTable(DemoPermissionTable::getTableName());
}
```

Код выведет:

```text
0
false
```

Запрет права `1` запретил и дочернее право `1.2`. Метод `add` не дал разрешить право `1.3` при запрещенном родителе.

## Наследование

Класс наследует [Bitrix\Main\Access\Entity\DataManager](../../entity/data-manager/index.md), а тот — [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md).

### Унаследованные методы

- Методы выборки `getList`, `getById`, `getRow`, `query` и методы записи [add](../../../orm/data/data-manager/add.md), [update](../../../orm/data/data-manager/update.md), `delete` работают как в классе [DataManager](../../../orm/data/data-manager/index.md). Методы `add` и `update` вызывают [checkFields](check-fields.md) и обработчики `onAfterAdd` и `onAfterUpdate`, которые запрещают дочерние права.
- Метод `deleteList` класса [Bitrix\Main\Access\Entity\DataManager](../../entity/data-manager/index.md) удаляет записи по фильтру ORM одним запросом `DELETE`. Метод не отправляет события ORM.

Если наследник переопределяет `onAfterAdd` или `onAfterUpdate`, вызовите в нем родительский метод. Иначе класс перестанет запрещать дочерние права.

## Смотрите также

- [DataManager](../../../orm/data/data-manager/index.md)
- [UserModel::getPermission](../../user/user-model/get-permission.md)
- [AccessRoleTable](../../role/access-role-table/index.md)
- [AccessRoleRelationTable](../../role/access-role-relation-table/index.md)
- [RoleUtil](../../role/role-util/index.md)
- [BaseAccessController](../../base-access-controller/index.md)
