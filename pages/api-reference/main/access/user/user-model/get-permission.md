---
title: Получить значение права UserModel::getPermission
description: Абстрактный метод UserModel::getPermission возвращает значение права пользователя по идентификатору права. Как читать права, решает наследник.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Абстрактный метод `UserModel::getPermission` возвращает значение права пользователя в подсистеме прав модуля. Наследник реализует метод сам, базовый класс права не читает. Модули обычно хранят значения прав ролей в наследнике ORM-класса [AccessPermissionTable](../../permission/access-permission-table/index.md). Правила контроллера доступа сравнивают значение права с нужным уровнем.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
abstract public function getPermission(string $permissionId): ?int;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `string` | Задает идентификатор права. Набор идентификаторов определяет модуль |

## Возвращаемое значение

Метод возвращает значение права целым числом или `null`. Что означают значения, решает наследник. Например:

- модель пользовательских полей `Bitrix\Main\UserField\Access\Model\UserModel` добавляет к сигнатуре необязательный параметр `int $userFieldId = 0`. Метод ищет записи таблицы прав [UserFieldPermissionTable](../../../user-field/access/permission/user-field-permission-table/index.md) — наследника [AccessPermissionTable](../../permission/access-permission-table/index.md) — по полю `ROLE_ID`, которого в этой таблице нет. Поэтому запрос выбрасывает исключение `Bitrix\Main\SystemException` с текстом `Unknown field definition`,
- модель модуля `stafftrack` всегда возвращает `0`.

## Примеры

**Пример.** Код объявляет модель, которая возвращает право `edit` со значением `1` для администратора и `null` для остальных пользователей:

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
        if ($permissionId === 'edit' && $this->isAdmin())
        {
            return 1;
        }

        return null;
    }
}

$user = DemoUserModel::createFromId(0);

var_dump($user->getPermission('edit'));
```

Код выведет `NULL`, потому что для пользователя с идентификатором `0` метод [isAdmin](is-admin.md) возвращает `false`.

## Смотрите также

- [UserModel::getRoles](get-roles.md)
- [AccessibleUser::getPermission](../accessible-user/get-permission.md)
- [AccessPermissionTable](../../permission/access-permission-table/index.md)
