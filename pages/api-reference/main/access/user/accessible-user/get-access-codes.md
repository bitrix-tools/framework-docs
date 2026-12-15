---
title: Получить коды доступа пользователя AccessibleUser::getAccessCodes
description: Метод AccessibleUser::getAccessCodes возвращает коды доступа пользователя — строки вида U1 или G1. Права в модулях выдают на коды доступа, поэтому по ним находят права и роли пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getAccessCodes` возвращает коды доступа пользователя. Код доступа — строка, которая обозначает пользователя, его группу, отдел или другое объединение, например `U1` или `G1`. Права в модулях выдают на коды доступа, поэтому по ним находят права и роли пользователя. Так поступает, например, модель пользовательского поля `Bitrix\Main\UserField\Access\Model\UserFieldModel`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getAccessCodes(): array;
```

## Возвращаемое значение

Метод возвращает массив кодов доступа строками.

## Особенности

Реализация [UserModel::getAccessCodes](../user-model/get-access-codes.md) читает коды через ORM-класс [Bitrix\Main\UserAccessTable](../../../user-access-table/index.md). Для пользователя с идентификатором `0` она возвращает пустой массив.

## Примеры

**Пример.** Функция проверяет, входит ли пользователь в группу «Администраторы» с кодом доступа `G1`. Код проверяет пользователя с идентификатором `1`:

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

function hasAccessCode(AccessibleUser $user, string $accessCode): bool
{
    return in_array($accessCode, $user->getAccessCodes(), true);
}

var_export(hasAccessCode(DemoUserModel::createFromId(1), 'G1'));
```

Код выведет `true`, если среди кодов доступа пользователя с идентификатором `1` есть `G1`, и `false` в остальных случаях.

## Смотрите также

- [AccessibleUser::getRoles](get-roles.md)
- [UserModel::getAccessCodes](../user-model/get-access-codes.md)
