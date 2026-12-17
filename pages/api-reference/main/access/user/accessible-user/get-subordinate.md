---
title: Определить связь с другим пользователем AccessibleUser::getSubordinate
description: Метод AccessibleUser::getSubordinate определяет, как другой пользователь связан с пользователем в структуре компании — он сам, подчиненный, руководитель, коллега по отделу или другой сотрудник.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getSubordinate` определяет, как переданный пользователь связан в структуре компании с пользователем, которого описывает объект.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getSubordinate(int $userId): int;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя, связь с которым нужно определить |

## Возвращаемое значение

Метод возвращает тип связи целым числом. Реализация [UserModel::getSubordinate](../user-model/get-subordinate.md) возвращает значение одной из констант `RELATION_*` класса [Bitrix\Main\Access\User\UserSubordinate](../user-subordinate/index.md). Значения констант, условия каждой связи и порядок проверки — на странице [UserModel::getSubordinate](../user-model/get-subordinate.md).

## Примеры

**Пример.** Функция проверяет, подчиняется ли пользователь руководителю или совпадает с ним. Код проверяет пользователя с идентификатором `1` относительно самого себя:

```php
<?php
use Bitrix\Main\Access\User\AccessibleUser;
use Bitrix\Main\Access\User\UserModel;
use Bitrix\Main\Access\User\UserSubordinate;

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

function isSelfOrSubordinate(AccessibleUser $manager, int $userId): bool
{
    return in_array(
        $manager->getSubordinate($userId),
        [UserSubordinate::RELATION_HIMSELF, UserSubordinate::RELATION_SUBORDINATE],
        true
    );
}

var_export(isSelfOrSubordinate(DemoUserModel::createFromId(1), 1));
```

Код выведет `true`: для того же пользователя метод возвращает `RELATION_HIMSELF` и не проверяет структуру компании.

## Смотрите также

- [AccessibleUser::getUserDepartments](get-user-departments.md)
- [UserModel::getSubordinate](../user-model/get-subordinate.md)
