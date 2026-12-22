---
title: UserGroupTable — ORM-класс привязок пользователей к группам
description: Класс Bitrix\Main\UserGroupTable читает через ORM привязки пользователей к группам вместе с датами начала и окончания членства в группе.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserGroupTable` — ORM-класс таблицы привязок пользователей к группам. Одна запись — членство одного пользователя в одной группе. Поля `DATE_ACTIVE_FROM` и `DATE_ACTIVE_TO` ограничивают срок членства.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают привязки, например участников группы или группы пользователя с датами членства. Метод [UserTable::getUserGroupIds](../user-table/get-user-group-ids.md) возвращает готовый список идентификаторов групп пользователя с учетом дат и активности групп.

Чтобы изменить группы пользователя, используйте методы `CUser::SetUserGroup`, `CUser::AppendUserGroup` и `CUser::RemoveUserGroup` классического API. Два последних метода вызывают `CUser::SetUserGroup`, если список групп меняется.

Метод `CUser::SetUserGroup` заменяет все привязки пользователя, кроме группы с идентификатором `2`, очищает кеш групп пользователя и отправляет событие `OnAfterSetUserGroup`. Если группы изменились, метод отмечает, что коды доступа провайдера `group` нужно пересчитать. По этой отметке класс `CAccess` пересчитывает коды `G` пользователя в [UserAccessTable](../user-access-table/index.md), когда в следующий раз читает его коды. Методы записи `UserGroupTable` этого не делают.

## Поля

### Основные поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `USER_ID` | `IntegerField` | Идентификатор пользователя. Часть первичного ключа |
| `GROUP_ID` | `IntegerField` | Идентификатор группы. Часть первичного ключа |
| `DATE_ACTIVE_FROM` | `DatetimeField` | Дата начала членства в группе. Пустое значение — без ограничения |
| `DATE_ACTIVE_TO` | `DatetimeField` | Дата окончания членства в группе. Пустое значение — без ограничения |

Первичный ключ составной — из полей `USER_ID` и `GROUP_ID`. У пользователя может быть только одна привязка к одной группе.

Класс сам не проверяет даты членства, это делает код, который читает таблицу. Членство действует, если поле `DATE_ACTIVE_FROM` пустое или не позже текущего момента, а поле `DATE_ACTIVE_TO` пустое или не раньше него. Например, так фильтрует привязки метод [UserTable::getUserGroupIds](../user-table/get-user-group-ids.md).

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `USER` | [Bitrix\Main\UserTable](../user-table/index.md) | Пользователь с идентификатором из `USER_ID`, соединение `LEFT JOIN` |
| `GROUP` | `Bitrix\Main\GroupTable` | Группа с идентификатором из `GROUP_ID`, соединение `LEFT JOIN` |

Связанные классы объявляют обратные связи — поле `GROUPS` в `UserTable` и поле `USER_GROUP` в `GroupTable`.

**Пример.** Код выводит идентификаторы групп, в которых пользователь с идентификатором `1` состоит сейчас. Код учитывает даты членства и активность группы:

```php
<?php
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\UserGroupTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$now = new DateTime();

$rows = UserGroupTable::getList([
    'select' => ['GROUP_ID'],
    'filter' => [
        '=USER_ID' => 1,
        '=GROUP.ACTIVE' => 'Y',
        [
            'LOGIC' => 'OR',
            '=DATE_ACTIVE_FROM' => null,
            '<=DATE_ACTIVE_FROM' => $now,
        ],
        [
            'LOGIC' => 'OR',
            '=DATE_ACTIVE_TO' => null,
            '>=DATE_ACTIVE_TO' => $now,
        ],
    ],
    'order' => ['GROUP_ID' => 'ASC'],
])->fetchAll();

echo implode(', ', array_column($rows, 'GROUP_ID'));
```

Код выведет `1, 3, 4`.

## Методы трейтов

Класс подключает два трейта, они добавляют методы записи:

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет привязки, которые подходят под фильтр, одним запросом |
| `addInsertIgnore` | [Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait](../orm/data/add-strategy/trait/add-insert-ignore-trait/index.md) | Добавляет привязку. Если привязка с таким первичным ключом уже есть, не меняет ее и возвращает успешный результат |
| `addInsertIgnoreMulti` | [Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait](../orm/data/add-strategy/trait/add-insert-ignore-trait/index.md) | Добавляет несколько привязок одним запросом и пропускает те, у которых первичный ключ уже есть |

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md). Кроме описания таблицы в `getTableName` и `getMap`, класс не объявляет своих методов.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [UserTable](../user-table/index.md)
- [UserTable::getUserGroupIds](../user-table/get-user-group-ids.md)
- [UserAccessTable](../user-access-table/index.md)
