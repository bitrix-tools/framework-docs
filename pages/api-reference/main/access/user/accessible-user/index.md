---
title: AccessibleUser — пользователь для проверки прав
description: Интерфейс Bitrix\Main\Access\User\AccessibleUser описывает пользователя, право которого проверяет контроллер доступа. Задает идентификатор, имя, роли, отделы, коды доступа, признак администратора, значения прав и связь с другим пользователем.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\User`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessibleUser` описывает пользователя, право которого проверяет [контроллер доступа](../../accessible-controller/index.md). Контроллер возвращает объект с этим интерфейсом методом [getUser](../../accessible-controller/get-user.md), а правила и фильтры доступа читают из него данные пользователя через защищенное свойство `$user`. Объект создает защищенный метод контроллера `loadUser`.

Интерфейс задает тип пользователя в системе прав: в сигнатурах методов `getUser` и `loadUser` класса [BaseAccessController](../../base-access-controller/index.md), в свойстве `$user` класса [AbstractAccessFilter](../../filter/abstract-access-filter/index.md) и в описании свойства `$user` класса [AbstractRule](../../rule/abstract-rule/index.md). Если ваш код принимает пользователя от контроллера, указывайте в типе параметра интерфейс, а не конкретную модель.

Свою модель пользователя обычно пишут наследником абстрактного класса [UserModel](../user-model/index.md). Он реализует все методы интерфейса, кроме [getRoles](get-roles.md) и [getPermission](get-permission.md). Так устроены модели модулей `tasks`, `sender`, `catalog`, `humanresources` и модель пользовательских полей модуля `main`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromId](create-from-id.md) | Создает объект пользователя по идентификатору. Статический метод | |
| [getUserId](get-user-id.md) | Возвращает идентификатор пользователя | |
| [getName](get-name.md) | Возвращает имя пользователя | |
| [getRoles](get-roles.md) | Возвращает роли пользователя в подсистеме прав | |
| [getUserDepartments](get-user-departments.md) | Возвращает идентификаторы отделов пользователя | |
| [isAdmin](is-admin.md) | Проверяет, администратор ли пользователь | |
| [getAccessCodes](get-access-codes.md) | Возвращает коды доступа пользователя | |
| [getPermission](get-permission.md) | Возвращает значение права пользователя | |
| [getSubordinate](get-subordinate.md) | Определяет, как другой пользователь связан с пользователем в структуре компании | |
| [setUserId](set-user-id.md) | Задает идентификатор пользователя | |

## Реализации

| Класс | Модуль | Собственные методы |
| --- | --- | --- |
| [UserModel](../user-model/index.md) | `main` | Нет. Абстрактный класс: реализует все методы, кроме `getRoles` и `getPermission`, их реализует наследник |

Интерфейс [Bitrix\Main\UserField\Access\UserAccessibleInterface](../../../user-field/access/user-accessible-interface/index.md) для пользовательских полей расширяет `AccessibleUser`. Он добавляет в метод `getPermission` необязательный параметр `int $groupId = 0`. Модель пользовательских полей `Bitrix\Main\UserField\Access\Model\UserModel` называет этот параметр `$userFieldId` и передает в нем идентификатор пользовательского поля.

## Как принимать пользователя в своем коде

**Пример.** Функция принимает любой объект с интерфейсом `AccessibleUser` и разрешает действие администратору или пользователю с правом `document_edit`. Код проверяет модель пользователя с идентификатором `0`:

```php
<?php
use Bitrix\Main\Access\User\AccessibleUser;
use Bitrix\Main\Access\User\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    public function getRoles(): array
    {
        return [];
    }

    public function getPermission(string $permissionId): ?int
    {
        return null;
    }
}

function canEditDocument(AccessibleUser $user): bool
{
    return $user->isAdmin() || ($user->getPermission('document_edit') ?? 0) >= 1;
}

var_export(canEditDocument(DemoUserModel::createFromId(0)));
```

Код выведет `false`: пользователь с идентификатором `0` не администратор, а модель не выдает права.

## Смотрите также

- [UserModel](../user-model/index.md)
- [AccessibleController](../../accessible-controller/index.md)
- [BaseAccessController](../../base-access-controller/index.md)
- [AbstractRule](../../rule/abstract-rule/index.md)
- [Права доступа к задачам](../../../../../modules/tasks/permissions.md)
