---
title: Задать идентификатор пользователя AccessibleUser::setUserId
description: Метод AccessibleUser::setUserId задает идентификатор пользователя и возвращает объект. Метод UserModel::createFromId вызывает его при создании объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::setUserId` задает идентификатор пользователя. Реализация [UserModel::createFromId](../user-model/create-from-id.md) вызывает его сама при создании объекта.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function setUserId(int $userId): AccessibleUser;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя |

## Возвращаемое значение

Метод возвращает объект, который реализует интерфейс `AccessibleUser`. Реализация [UserModel::setUserId](../user-model/set-user-id.md) возвращает тот же объект, у которого метод вызвали.

## Особенности

Реализация `UserModel::setUserId` меняет только идентификатор. Данные, которые модель уже прочитала, остаются от прежнего пользователя. Кроме того, `UserModel::createFromId` хранит объект под исходным идентификатором, и после смены идентификатора повторный вызов `createFromId` с исходным идентификатором вернет объект с новым. Чтобы получить объект другого пользователя, вызовите [createFromId](create-from-id.md) с его идентификатором.

## Примеры

**Пример.** Функция задает объекту пользователя идентификатор и сразу читает его из возвращенного объекта. Код передает функции новую модель и идентификатор `5`:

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

function assignUserId(AccessibleUser $user, int $userId): int
{
    return $user->setUserId($userId)->getUserId();
}

echo assignUserId(DemoUserModel::createFromId(0), 5);
```

Код выведет `5`. Модель остается в хранилище `createFromId` под идентификатором `0`, поэтому в рабочем коде получайте модель нужного пользователя методом `createFromId`.

## Смотрите также

- [AccessibleUser::createFromId](create-from-id.md)
- [UserModel::setUserId](../user-model/set-user-id.md)
