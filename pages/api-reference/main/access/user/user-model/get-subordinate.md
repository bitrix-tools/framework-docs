---
title: Определить связь с другим пользователем UserModel::getSubordinate
description: Метод UserModel::getSubordinate определяет, как другой пользователь связан с пользователем модели в структуре компании — подчиненный, руководитель, коллега по отделу или другой сотрудник.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::getSubordinate` определяет, как переданный пользователь связан с пользователем модели в структуре компании. Метод вызывает метод [getSubordinate](../user-subordinate/get-subordinate.md) класса [Bitrix\Main\Access\User\UserSubordinate](../user-subordinate/index.md). Метод читает структуру компании из модуля `intranet` и определяет отделы по списку сотрудников этой структуры, а не по полю `UF_DEPARTMENT`.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function getSubordinate(int $userId): int
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя, связь с которым нужно определить |

## Возвращаемое значение

Метод возвращает значение константы класса [Bitrix\Main\Access\User\UserSubordinate](../user-subordinate/index.md). Метод проверяет условия по порядку и возвращает первое подходящее значение.

| Константа | Значение | Когда метод возвращает значение |
| --- | --- | --- |
| `RELATION_HIMSELF` | `1` | Переданный идентификатор совпадает с идентификатором пользователя модели |
| `RELATION_OTHER` | `0` | Модуль `intranet` не подключается |
| `RELATION_SUBORDINATE` | `3` | Пользователь модели — руководитель отдела переданного пользователя или одного из вышестоящих отделов |
| `RELATION_DIRECTOR` | `4` | Переданный пользователь — руководитель отдела, в котором работает пользователь модели. Вышестоящие отделы метод не проверяет |
| `RELATION_DEPARTMENT` | `2` | Пользователи работают в одном отделе |
| `RELATION_OTHER_DIRECTOR` | `5` | Переданный пользователь руководит любым отделом структуры, в том числе вышестоящим отделом пользователя модели |
| `RELATION_OTHER` | `0` | Пользователи работают в разных отделах и не руководят отделами друг друга, а переданный пользователь не руководит ни одним отделом |

Класс [UserSubordinate](../user-subordinate/index.md) хранит результат проверки по структуре компании в статическом свойстве до конца выполнения скрипта.

## Примеры

**Пример.** Код определяет, подчиняется ли пользователь с идентификатором `7` пользователю с идентификатором `1`:

```php
<?php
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

$relation = DemoUserModel::createFromId(1)->getSubordinate(7);

echo $relation === UserSubordinate::RELATION_SUBORDINATE ? 'subordinate' : 'not subordinate';
```

Код выведет `subordinate`, если пользователь с идентификатором `1` руководит отделом пользователя с идентификатором `7` или вышестоящим отделом.

## Смотрите также

- [UserModel::getUserDepartments](get-user-departments.md)
- [AccessibleUser::getSubordinate](../accessible-user/get-subordinate.md)
