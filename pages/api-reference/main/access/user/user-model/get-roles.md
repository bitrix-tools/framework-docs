---
title: Получить роли пользователя UserModel::getRoles
description: Абстрактный метод UserModel::getRoles возвращает роли пользователя в подсистеме прав. Состав массива определяет наследник.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Абстрактный метод `UserModel::getRoles` возвращает роли пользователя в подсистеме прав модуля. Наследник реализует метод сам, базовый класс роли не читает. Правила контроллера доступа вызывают метод, чтобы проверить роль пользователя.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
abstract public function getRoles(): array;
```

## Возвращаемое значение

Метод возвращает массив ролей. Что лежит в массиве, решает наследник. Например:

- модель модуля `tasks` `Bitrix\Tasks\Access\Model\UserModel` выбирает идентификаторы ролей из таблицы связей — наследника [AccessRoleRelationTable](../../role/access-role-relation-table/index.md) — по кодам доступа пользователя и возвращает их целыми числами,
- модель пользовательских полей `Bitrix\Main\UserField\Access\Model\UserModel` для пользователя с идентификатором `0` и для пользователя без кодов доступа возвращает пустой массив. В остальных случаях метод обращается к классу `Bitrix\Main\UserField\Access\Role\UserFieldRoleRelationTable`, которого нет в модуле `main`. Вызов завершается ошибкой PHP о ненайденном классе,
- модель модуля `stafftrack` всегда возвращает пустой массив.

Базовый класс объявляет защищенное свойство `$roles` со значением `null`. Наследник может сохранять в нем прочитанные роли, как модель пользовательских полей.

## Примеры

**Пример.** Код объявляет модель, которая читает роли один раз, и выводит число ролей:

```php
<?php
use Bitrix\Main\Access\User\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    public function getRoles(): array
    {
        if ($this->roles === null)
        {
            $this->roles = $this->isAdmin() ? ['admin'] : ['viewer'];
        }

        return $this->roles;
    }

    public function getPermission(string $permissionId): ?int
    {
        return null;
    }
}

$user = DemoUserModel::createFromId(1);

echo count($user->getRoles());
```

Код выведет `1`.

## Смотрите также

- [UserModel::getPermission](get-permission.md)
- [UserModel::getAccessCodes](get-access-codes.md)
- [AccessRoleRelationTable](../../role/access-role-relation-table/index.md)
- [AccessibleUser::getRoles](../accessible-user/get-roles.md)
