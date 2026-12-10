---
title: Получить идентификатор пользователя AccessibleUser::getUserId
description: Метод AccessibleUser::getUserId возвращает идентификатор пользователя, право которого проверяет контроллер доступа. Правила сравнивают его, например, с идентификатором владельца объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getUserId` возвращает идентификатор пользователя. Правила проверки сравнивают его, например, с идентификатором владельца или участника объекта. Так часто поступают правила модуля `tasks`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getUserId(): int;
```

## Возвращаемое значение

Метод возвращает идентификатор пользователя целым числом. Реализация [UserModel::getUserId](../user-model/get-user-id.md) возвращает идентификатор, который задали методом `setUserId` или `createFromId`.

## Примеры

**Пример.** Функция проверяет, владеет ли пользователь объектом. Код проверяет пользователя с идентификатором `1` для владельцев `1` и `2`:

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

function isOwner(AccessibleUser $user, int $ownerId): bool
{
    return $user->getUserId() === $ownerId;
}

$user = DemoUserModel::createFromId(1);

var_export(isOwner($user, 1));
echo ' ';
var_export(isOwner($user, 2));
```

Код выведет `true false`.

## Смотрите также

- [AccessibleUser::setUserId](set-user-id.md)
- [UserModel::getUserId](../user-model/get-user-id.md)
