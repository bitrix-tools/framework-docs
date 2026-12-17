---
title: Получить отделы пользователя UserModel::getUserDepartments
description: Метод UserModel::getUserDepartments возвращает идентификаторы отделов пользователя из поля UF_DEPARTMENT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::getUserDepartments` возвращает идентификаторы отделов пользователя. Метод читает пользовательское поле `UF_DEPARTMENT` через ORM-класс [UserTable](../../../user-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function getUserDepartments(): array
```

## Возвращаемое значение

Метод возвращает массив значений поля `UF_DEPARTMENT` пользователя. Если поле пустое, метод возвращает пустой массив.

Метод читает поле один раз и сохраняет результат в объекте модели. Кроме того, класс [Bitrix\Main\Access\User\UserSubordinate](../user-subordinate/index.md) хранит результат запроса в статическом свойстве до конца выполнения скрипта. Если отделы пользователя изменятся за это время, метод вернет прежний список.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | У пользователей нет пользовательского поля `UF_DEPARTMENT`. ORM-запрос завершается ошибкой «Unknown field definition» |

## Примеры

**Пример.** Код выводит идентификаторы отделов пользователя через запятую:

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

$departments = DemoUserModel::createFromId(1)->getUserDepartments();

echo $departments ? implode(', ', $departments) : 'no departments';
```

Код выведет идентификаторы отделов пользователя с идентификатором `1` или `no departments`, если поле `UF_DEPARTMENT` пустое. Если у пользователей нет поля `UF_DEPARTMENT`, код завершится исключением `\Bitrix\Main\SystemException`.

## Смотрите также

- [UserModel::getSubordinate](get-subordinate.md)
- [UserTable](../../../user-table/index.md)
- [AccessibleUser::getUserDepartments](../accessible-user/get-user-departments.md)
