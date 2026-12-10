---
title: UserModel — модель пользователя для проверки прав
description: Абстрактный класс Bitrix\Main\Access\User\UserModel — модель пользователя, с которой работают контроллеры доступа. Возвращает отделы, коды доступа, признак администратора и связь с другим пользователем, а роли и права задает наследник.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\User`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserModel` — основа модели пользователя в системе прав модуля. Контроллер доступа — наследник `Bitrix\Main\Access\BaseAccessController` — создает модель в методе `loadUser`, а правила проверки читают из нее данные пользователя. Класс реализует интерфейс [AccessibleUser](../accessible-user/index.md).

Класс абстрактный, конструктор защищенный. Статический метод [createFromId](create-from-id.md) наследника создает объект. Свои модели пользователя есть, например, у модулей `tasks`, `calendar`, `sender` и у пользовательских полей модуля `main` — класс `Bitrix\Main\UserField\Access\Model\UserModel`.

Базовый класс сам читает отделы и коды доступа пользователя, проверяет признак администратора и определяет связь с другим пользователем по структуре компании. Роли и права своей подсистемы возвращает наследник. Значения прав ролей модули обычно хранят в наследнике ORM-класса [AccessPermissionTable](../../permission/access-permission-table/index.md).

Пример контроллера доступа — в статье [Права доступа к задачам](../../../../../modules/tasks/permissions.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromId](create-from-id.md) | Создает модель пользователя по идентификатору или возвращает уже созданную | |
| [getRoles](get-roles.md) | Возвращает роли пользователя в подсистеме. Абстрактный метод | |
| [getPermission](get-permission.md) | Возвращает значение права пользователя. Абстрактный метод | |
| [getUserId](get-user-id.md) | Возвращает идентификатор пользователя | |
| [setUserId](set-user-id.md) | Задает идентификатор пользователя | |
| [getName](get-name.md) | Возвращает имя пользователя, которое заполнил наследник | |
| [getUserDepartments](get-user-departments.md) | Возвращает идентификаторы отделов пользователя | |
| [isAdmin](is-admin.md) | Проверяет, входит ли пользователь в группу администраторов | |
| [getAccessCodes](get-access-codes.md) | Возвращает коды доступа пользователя | |
| [getSubordinate](get-subordinate.md) | Определяет, как другой пользователь связан с пользователем модели в структуре компании | |

## Как написать свою модель

Наследуйте класс от `UserModel` и реализуйте два абстрактных метода:

- [getRoles](get-roles.md) — возвращает роли пользователя в вашей подсистеме,
- [getPermission](get-permission.md) — возвращает значение права по его идентификатору.

Чтобы не читать данные повторно, сохраняйте роли в защищенном свойстве `$roles`. Базовый класс объявляет свойство со значением `null`. Отделы, коды доступа и признак администратора базовый класс сохраняет в свойствах `$userDepartments`, `$accessCodes` и `$isAdmin`.

Метод [getName](get-name.md) не загружает имя пользователя из базы данных. Если ваш код вызывает этот метод, заполните свойство `$name` в наследнике или переопределите метод.

**Пример.** Код объявляет модель, которая берет роли из кодов доступа пользователя и выдает администратору право `edit`, и выводит роли:

```php
<?php
use Bitrix\Main\Access\User\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    private const ROLE_MAP = [
        'G1' => 'admin',
    ];

    public function getRoles(): array
    {
        if ($this->roles === null)
        {
            $this->roles = array_values(array_intersect_key(
                self::ROLE_MAP,
                array_flip($this->getAccessCodes())
            ));
        }

        return $this->roles;
    }

    public function getPermission(string $permissionId): ?int
    {
        if ($permissionId === 'edit' && in_array('admin', $this->getRoles(), true))
        {
            return 1;
        }

        return null;
    }
}

$user = DemoUserModel::createFromId(1);

echo implode(', ', $user->getRoles());
```

Если среди кодов доступа пользователя с идентификатором `1` есть код группы администраторов `G1`, код выведет `admin`.

## Смотрите также

- [AccessibleUser](../accessible-user/index.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
- [AccessRoleRelationTable](../../role/access-role-relation-table/index.md)
- [CurrentUser](../../../engine/current-user/index.md)
- [UserTable](../../../user-table/index.md)
- [Права доступа к задачам](../../../../../modules/tasks/permissions.md)
