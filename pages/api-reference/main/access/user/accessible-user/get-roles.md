---
title: Получить роли пользователя AccessibleUser::getRoles
description: Метод AccessibleUser::getRoles возвращает роли пользователя в подсистеме прав модуля. Что лежит в массиве, решает реализация.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getRoles` возвращает роли пользователя в подсистеме прав модуля. Что лежит в массиве, решает реализация. Например, модели модулей `tasks` и `sender` возвращают целочисленные идентификаторы ролей из таблиц связей — наследников [AccessRoleRelationTable](../../role/access-role-relation-table/index.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getRoles(): array;
```

## Возвращаемое значение

Метод возвращает массив ролей пользователя.

## Особенности

Класс [UserModel](../user-model/index.md) объявляет метод абстрактным, роли возвращает наследник. Примеры реализаций — на странице [UserModel::getRoles](../user-model/get-roles.md).

## Примеры

**Пример.** Функция проверяет, есть ли у пользователя роль. Модель в примере выдает роль `editor` пользователю с идентификатором `1`. Код проверяет пользователей с идентификаторами `1` и `2`:

```php
<?php
use Bitrix\Main\Access\User\AccessibleUser;
use Bitrix\Main\Access\User\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    private const ROLES = [1 => ['editor']];

    public function getRoles(): array
    {
        return self::ROLES[$this->getUserId()] ?? [];
    }

    public function getPermission(string $permissionId): ?int
    {
        return null;
    }
}

function hasRole(AccessibleUser $user, string $role): bool
{
    return in_array($role, $user->getRoles(), true);
}

var_export(hasRole(DemoUserModel::createFromId(1), 'editor'));
echo ' ';
var_export(hasRole(DemoUserModel::createFromId(2), 'editor'));
```

Код выведет `true false`.

## Смотрите также

- [AccessibleUser::getPermission](get-permission.md)
- [UserModel::getRoles](../user-model/get-roles.md)
- [AccessRoleRelationTable](../../role/access-role-relation-table/index.md)
