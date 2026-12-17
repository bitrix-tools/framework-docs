---
title: DataManager — основа ORM-классов подсистемы прав
description: Класс Bitrix\Main\Access\Entity\DataManager — родитель ORM-классов подсистемы прав. Добавляет к ORM-классу таблицы метод deleteList, который удаляет записи по фильтру одним запросом DELETE.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `DataManager` — родитель ORM-классов подсистемы прав: ролей, прав и связей ролей. Наследуйте его, если ваша таблица хранит данные прав и записи из нее удаляют пачкой по условию.

Класс добавляет к [DataManager ORM](../../../orm/data/data-manager/index.md) один метод — [deleteList](delete-list.md). Метод удаляет записи одной командой `DELETE`: без событий ORM и без чтения записей в память.

Так [RoleUtil::deleteRole](../../role/role-util/delete-role.md) при удалении роли очищает ее связи и права: вызывает `deleteList` у наследников [AccessRoleRelationTable](../../role/access-role-relation-table/index.md) и [AccessPermissionTable](../../permission/access-permission-table/index.md).

Метод [delete](../../../orm/data/data-manager/delete.md) удаляет одну запись по первичному ключу, отправляет события ORM и очищает кеш выборок. Для одной записи вызывайте его.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [deleteList](delete-list.md) | Удаляет записи, которые подходят под фильтр, одним запросом `DELETE` | |

## Наследники

| Класс | Модуль | Отличия от базового класса |
| --- | --- | --- |
| [AccessPermissionTable](../../permission/access-permission-table/index.md) | `main` | Проверяет родительское право при записи, не поддерживает `addMulti` и `updateMulti` |
| [AccessRoleTable](../../role/access-role-table/index.md) | `main` | — |
| [AccessRoleRelationTable](../../role/access-role-relation-table/index.md) | `main` | — |

## Наследование

Класс наследует `Bitrix\Main\ORM\Data\DataManager` — базовый ORM-класс таблицы. Методы `getTableName`, `getMap`, `getList`, `getById`, `getRow`, `getCount`, `query`, `createObject`, `add`, `update`, `delete` и остальные работают так, как описано на странице [DataManager](../../../orm/data/data-manager/index.md). Своей страницы в справочнике эти методы здесь не получают.

Собственный метод у класса один — [deleteList](delete-list.md). От методов записи базового класса он отличается тем, что не отправляет события ORM, не проверяет поля и не очищает кеш выборок.

## Смотрите также

- [DataManager](../../../orm/data/data-manager/index.md)
- [DeleteByFilterTrait](../../../orm/data/internal/delete-by-filter-trait/index.md) — похожий метод `deleteByFilter` для обычных ORM-классов
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
- [RoleUtil](../../role/role-util/index.md)
