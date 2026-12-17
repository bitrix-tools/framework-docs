---
title: UserSubordinate — проверка связи пользователей по оргструктуре
description: Класс Bitrix\Main\Access\User\UserSubordinate определяет, как два пользователя связаны в структуре компании, и возвращает отделы пользователя и вышестоящие отделы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\User`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс определяет связь двух пользователей в структуре компании — подчиненный, руководитель, коллега по отделу или другой сотрудник. Такую связь проверяют правила доступа, которые ограничивают действие кругом подчиненных и руководителей. Модель пользователя [UserModel](../user-model/index.md) вызывает класс в методах [getSubordinate](../user-model/get-subordinate.md) и [getUserDepartments](../user-model/get-user-departments.md).

Структуру компании класс читает из модуля `intranet`. На установке без модуля метод [getSubordinate](get-subordinate.md) различает только совпадение идентификаторов, метод [getParentDepartments](get-parent-departments.md) не выполняется, а метод [getDepartmentsByUserId](get-departments-by-user-id.md) не находит поле `UF_DEPARTMENT`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект и сохраняет идентификатор пользователя, для которого проверяют связь | |
| [getSubordinate](get-subordinate.md) | Определяет связь переданного пользователя с пользователем объекта | |
| [getDepartmentsByUserId](get-departments-by-user-id.md) | Возвращает идентификаторы отделов пользователя из поля `UF_DEPARTMENT`. Статический метод | |
| [getParentDepartments](get-parent-departments.md) | Возвращает идентификаторы вышестоящих отделов. Статический метод | |

## Константы класса

Метод [getSubordinate](get-subordinate.md) возвращает значение одной из констант. Константа описывает связь переданного пользователя с пользователем объекта.

| Константа | Значение | Связь |
| --- | --- | --- |
| `RELATION_OTHER` | `0` | Пользователи не связаны по структуре компании |
| `RELATION_HIMSELF` | `1` | Передан тот же пользователь |
| `RELATION_DEPARTMENT` | `2` | Пользователи состоят в одном отделе |
| `RELATION_SUBORDINATE` | `3` | Переданный пользователь подчиняется пользователю объекта |
| `RELATION_DIRECTOR` | `4` | Переданный пользователь руководит отделом пользователя объекта |
| `RELATION_OTHER_DIRECTOR` | `5` | Переданный пользователь руководит отделом структуры компании |

Метод проверяет условия по порядку и возвращает первую подходящую связь. Порядок проверок описан на странице [getSubordinate](get-subordinate.md).

## Смотрите также

- [UserModel](../user-model/index.md)
- [UserModel::getSubordinate](../user-model/get-subordinate.md)
- [UserModel::getUserDepartments](../user-model/get-user-departments.md)
- [AccessibleUser](../accessible-user/index.md)
- [UserTable](../../../user-table/index.md)
- [Узлы структуры компании](../../../../../modules/humanresources/nodes.md)
