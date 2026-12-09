---
title: Проверить, администратор ли пользователь AccessibleUser::isAdmin
description: Метод AccessibleUser::isAdmin проверяет, администратор ли пользователь. Правила проверки часто разрешают администратору действие без других проверок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::isAdmin` проверяет, администратор ли пользователь. Правила проверки часто разрешают администратору действие без других проверок. Так поступают, например, многие правила модуля `tasks`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function isAdmin(): bool;
```

## Возвращаемое значение

Метод возвращает `true`, если пользователь администратор, и `false`, если нет.

## Особенности

Реализация [UserModel::isAdmin](../user-model/is-admin.md) возвращает `true`, если пользователь входит в группу с идентификатором `1` — «Администраторы». Для пользователя с идентификатором `0` она возвращает `false`.

## Примеры

**Пример.** Функция разрешает действие администратору или владельцу объекта. Код проверяет неавторизованного посетителя — пользователя с идентификатором `0` — для объекта, которым владеет пользователь с идентификатором `1`:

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

function canManage(AccessibleUser $user, int $ownerId): bool
{
    if ($user->isAdmin())
    {
        return true;
    }

    return $user->getUserId() === $ownerId;
}

var_export(canManage(DemoUserModel::createFromId(0), 1));
```

Код выведет `false`: пользователь с идентификатором `0` не администратор и не владелец объекта.

## Смотрите также

- [AccessibleUser::getPermission](get-permission.md)
- [UserModel::isAdmin](../user-model/is-admin.md)
