---
title: AccessCode — разбор кода доступа
description: Класс Bitrix\Main\Access\AccessCode разбирает код доступа вида U1, G1 или DR15 — возвращает тип объекта, префикс, идентификатор и сигнатуру кода, а статическим методом isValid проверяет формат кода.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Код доступа — строка, которая обозначает пользователя, группу, отдел или другое объединение пользователей, например `U1`, `G1` или `DR15`. Модули выдают права на коды доступа. Класс `AccessCode` разбирает код на тип объекта, префикс и идентификатор. Статический метод [isValid](is-valid.md) проверяет формат кода.

Класс используют, например, так:

- [UserModel::getAccessCodes](../user/user-model/get-access-codes.md) добавляет к кодам пользователя их сигнатуры,
- [RoleUtil::updateRoleRelations](../role/role-util/update-role-relations.md) проверяет формат кодов перед тем, как сохранить их в [связях роли](../role/access-role-relation-table/index.md),
- страницы настройки прав модулей, например `catalog`, по типу и идентификатору кода находят пользователя, отдел или группу, чтобы показать их в списке.

Класс проверяет только формат кода. Существует ли пользователь, группа или отдел с таким идентификатором, класс не проверяет.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [isValid](is-valid.md) | Проверяет, подходит ли строка под один из известных форматов кода доступа. Статический метод | |
| [__construct](construct.md) | Создает объект и сразу разбирает код доступа | |
| [getSignature](get-signature.md) | Возвращает сигнатуру кода — префикс и идентификатор без суффикса | |
| [getEntityType](get-entity-type.md) | Возвращает тип объекта, который обозначает код | |
| [getEntityPrefix](get-entity-prefix.md) | Возвращает префикс кода | |
| [getEntityId](get-entity-id.md) | Возвращает идентификатор из кода | |

## Форматы кодов {#formats}

Класс распознает коды по регулярным выражениям из публичного статического свойства `$map`. Ключ свойства — шаблон кода, значение — тип объекта. Шаблоны не пересекаются, поэтому код подходит не больше чем под один из них. Шаблоны учитывают регистр и проверяют строку от начала до конца, но допускают перевод строки в конце.

| Префикс | Формат | Константа шаблона | Тип объекта |
| --- | --- | --- | --- |
| `D` | `D<число>` | `AC_DEPARTMENT` | `departments` |
| `DR` | `DR<число>` | `AC_ALL_DEPARTMENT` | `departments` |
| `IU` | `IU<число>` | `AC_INTRANET_USER` | `users` |
| `G` | `G<число>` | `AC_GROUP` | `groups` |
| `U` | `U<число>` | `AC_USER` | `users` |
| `SG` | `SG<число>`, после числа может стоять суффикс `_A`, `_E` или `_K` | `AC_SOCNETGROUP` | `sonetgroups` |
| `SU` | `SU<число>`, после числа может стоять суффикс `_M` | `AC_SOCNETUSER` | `other` |
| `CHAT` | `CHAT<число>` | `AC_CHAT` | `chat` |
| `AD` | `AD` или `AD<число>` | `AC_ACCESS_DIRECTOR` | `access_director` |
| `AE` | `AE` или `AE<число>` | `AC_ACCESS_EMPLOYEE` | `access_employee` |
| `AT` | `AT` или `AT<число>` | `AC_ACCESS_DEPUTY` | `access_deputy` |
| `ATD` | `ATD` или `ATD<число>` | `AC_ACCESS_TEAM_DIRECTOR` | `access_team_director` |
| `ATE` | `ATE` или `ATE<число>` | `AC_ACCESS_TEAM_EMPLOYEE` | `access_team_employee` |
| `ATT` | `ATT` или `ATT<число>` | `AC_ACCESS_TEAM_DEPUTY` | `access_team_deputy` |
| `SND` | `SND<число>` | `AC_STRUCTURE_DEPARTMENT` | `structuredepartments` |
| `SNDR` | `SNDR<число>` | `AC_ALL_STRUCTURE_DEPARTMENT` | `structuredepartments` |
| `SNT` | `SNT<число>` | `AC_STRUCTURE_TEAM` | `structureteams` |
| `SNTR` | `SNTR<число>` | `AC_ALL_STRUCTURE_TEAM` | `structureteams` |

Префиксы `AD`, `AE`, `AT`, `ATD`, `ATE` и `ATT` есть и в отдельных константах `ACCESS_DIRECTOR`, `ACCESS_EMPLOYEE`, `ACCESS_DEPUTY`, `ACCESS_TEAM_DIRECTOR`, `ACCESS_TEAM_EMPLOYEE` и `ACCESS_TEAM_DEPUTY`. Типы объектов есть в константах `TYPE_*`, например `TYPE_USER` со значением `users`. Класс объявляет константу `TYPE_USER_ALL`, но не сопоставляет ее ни одному шаблону.

Код узла структуры компании с префиксом `SN`, например `SN15`, класс не распознает: такого шаблона в свойстве `$map` нет.

**Пример.** Пример разбирает несколько кодов доступа и выводит тип объекта, префикс, идентификатор и сигнатуру каждого:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['U1', 'DR15', 'SG7_K', 'AE', 'X1'] as $code)
{
    $accessCode = new AccessCode($code);

    echo $code . ': '
        . $accessCode->getEntityType() . ', '
        . $accessCode->getEntityPrefix() . ', '
        . $accessCode->getEntityId() . ', '
        . var_export($accessCode->getSignature(), true)
        . PHP_EOL;
}
```

Код выведет:

```text
U1: users, U, 1, 'U1'
DR15: departments, DR, 15, 'DR15'
SG7_K: sonetgroups, SG, 7, 'SG7'
AE: access_employee, AE, 0, 'AE0'
X1: other, , 0, NULL
```

## Смотрите также

- [UserModel::getAccessCodes](../user/user-model/get-access-codes.md)
- [AccessibleUser::getAccessCodes](../user/accessible-user/get-access-codes.md)
- [AccessRoleRelationTable](../role/access-role-relation-table/index.md)
- [RoleUtil](../role/role-util/index.md)
- [Узлы структуры компании](../../../../modules/humanresources/nodes.md)
