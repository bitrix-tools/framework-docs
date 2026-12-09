---
title: Создать объект пользователя AccessibleUser::createFromId
description: Статический метод AccessibleUser::createFromId создает объект пользователя для проверки прав по идентификатору. Контроллер доступа вызывает его в методе loadUser.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::createFromId` создает объект пользователя для проверки прав по идентификатору. Контроллер доступа обычно вызывает его в защищенном методе `loadUser`. Так устроен, например, контроллер пользовательских полей `Bitrix\Main\UserField\Access\UserFieldAccessController`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public static function createFromId(int $userId): AccessibleUser;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя |

## Возвращаемое значение

Метод возвращает объект, который реализует интерфейс `AccessibleUser`.

## Особенности

Реализация может сузить тип возвращаемого значения. Например, [UserModel::createFromId](../user-model/create-from-id.md) объявлен с типом `static`.

Интерфейс не задает, возвращает ли метод тот же объект при повторном вызове. Это решает реализация. Например, `UserModel::createFromId` хранит созданные объекты и при повторном вызове с тем же идентификатором возвращает тот же объект.

## Примеры

**Пример.** Функция создает объект пользователя по имени класса, поэтому работает с любой реализацией интерфейса. Код создает модель пользователя с идентификатором `5` и выводит идентификатор:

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

/**
 * @param class-string<AccessibleUser> $userClass
 */
function createAccessUser(string $userClass, int $userId): AccessibleUser
{
    if (!is_subclass_of($userClass, AccessibleUser::class))
    {
        throw new \InvalidArgumentException('Class must implement AccessibleUser');
    }

    return $userClass::createFromId($userId);
}

echo createAccessUser(DemoUserModel::class, 5)->getUserId();
```

Код выведет `5`.

## Смотрите также

- [AccessibleUser::setUserId](set-user-id.md)
- [UserModel::createFromId](../user-model/create-from-id.md)
- [AccessibleItem::createFromId](../../accessible-item/create-from-id.md)
