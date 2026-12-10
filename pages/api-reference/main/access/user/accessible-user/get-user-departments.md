---
title: Получить отделы пользователя AccessibleUser::getUserDepartments
description: Метод AccessibleUser::getUserDepartments возвращает идентификаторы отделов, в которых работает пользователь. Правила проверяют по ним доступ к объектам отдела.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getUserDepartments` возвращает идентификаторы отделов пользователя. Правила проверки используют их, например, чтобы дать доступ к объектам отдела пользователя.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getUserDepartments(): array;
```

## Возвращаемое значение

Метод возвращает массив идентификаторов отделов.

## Особенности

Реализация [UserModel::getUserDepartments](../user-model/get-user-departments.md) читает пользовательское поле `UF_DEPARTMENT` и сохраняет результат до конца выполнения скрипта. Если поле пустое, она возвращает пустой массив. Если у пользователей нет поля `UF_DEPARTMENT`, она выбрасывает `\Bitrix\Main\SystemException`.

## Примеры

**Пример.** Функция проверяет, работает ли пользователь в отделе. Код проверяет пользователя с идентификатором `1` и отдел `5`:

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

function worksInDepartment(AccessibleUser $user, int $departmentId): bool
{
    return in_array($departmentId, array_map('intval', $user->getUserDepartments()), true);
}

var_export(worksInDepartment(DemoUserModel::createFromId(1), 5));
```

Код выведет `true`, если в поле `UF_DEPARTMENT` пользователя с идентификатором `1` есть отдел `5`, и `false` в остальных случаях. Если у пользователей нет поля `UF_DEPARTMENT`, например на установке без модуля `intranet`, код выбросит `\Bitrix\Main\SystemException`.

## Смотрите также

- [AccessibleUser::getSubordinate](get-subordinate.md)
- [UserModel::getUserDepartments](../user-model/get-user-departments.md)
