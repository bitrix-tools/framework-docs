---
title: Получить идентификатор пользователя UserModel::getUserId
description: Метод UserModel::getUserId возвращает идентификатор пользователя, для которого создана модель.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::getUserId` возвращает идентификатор пользователя модели. Методы [createFromId](create-from-id.md) и [setUserId](set-user-id.md) задают идентификатор.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function getUserId(): int
```

## Возвращаемое значение

Метод возвращает идентификатор пользователя целым числом. Для модели без пользователя, которую создали с идентификатором `0`, метод возвращает `0`.

## Примеры

**Пример.** Код создает модель пользователя с идентификатором `5` и выводит идентификатор:

```php
<?php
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

echo DemoUserModel::createFromId(5)->getUserId();
```

Код выведет `5`.

## Смотрите также

- [UserModel::setUserId](set-user-id.md)
- [UserModel::createFromId](create-from-id.md)
- [AccessibleUser::getUserId](../accessible-user/get-user-id.md)
