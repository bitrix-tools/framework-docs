---
title: Задать идентификатор пользователя UserModel::setUserId
description: Метод UserModel::setUserId задает идентификатор пользователя модели и возвращает объект модели. Прочитанные данные метод не сбрасывает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::setUserId` задает идентификатор пользователя модели. Метод [createFromId](create-from-id.md) вызывает его сам при создании объекта.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function setUserId(int $userId): AccessibleUser
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя |

## Возвращаемое значение

Метод возвращает объект модели, у которого его вызвали.

Метод меняет только идентификатор. Имя, отделы, признак администратора, коды доступа и роли, которые модель уже прочитала, остаются от прежнего пользователя.

Метод [createFromId](create-from-id.md) хранит объект под исходным идентификатором. Если сменить идентификатор у такого объекта, повторный вызов `createFromId` с исходным идентификатором вернет объект с новым идентификатором. Чтобы получить модель другого пользователя, вызовите `createFromId` с его идентификатором.

## Примеры

**Пример.** Код меняет идентификатор у модели, которую вернул `createFromId`, и снова запрашивает модель по исходному идентификатору:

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

DemoUserModel::createFromId(5)->setUserId(7);

echo DemoUserModel::createFromId(5)->getUserId();
```

Код выведет `7`.

## Смотрите также

- [UserModel::getUserId](get-user-id.md)
- [UserModel::createFromId](create-from-id.md)
- [AccessibleUser::setUserId](../accessible-user/set-user-id.md)
