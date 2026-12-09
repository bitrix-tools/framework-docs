---
title: Получить имя пользователя AccessibleUser::getName
description: Метод AccessibleUser::getName возвращает имя пользователя строкой. Откуда берется имя, решает реализация.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getName` возвращает имя пользователя. Откуда берется имя, решает реализация.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getName(): string;
```

## Возвращаемое значение

Метод возвращает имя пользователя строкой.

## Особенности

Реализация [UserModel::getName](../user-model/get-name.md) не загружает имя из базы данных. Для пользователя с идентификатором `0` она возвращает пустую строку. Для другого пользователя возвращает значение свойства `$name`, которое должен заполнить наследник. Если свойство не заполнено, метод выбрасывает `\TypeError`. Модели пользователя модулей, например `tasks`, `calendar` и `sender`, свойство не заполняют и метод не переопределяют. Чтобы вызывать `getName`, переопределите метод в своей модели, как в примере ниже.

## Примеры

**Пример.** Функция возвращает подпись пользователя: имя или идентификатор, если имя пустое. Код выводит подпись для модели, которая берет имя из массива, и для пользователя с идентификатором `0`:

```php
<?php
use Bitrix\Main\Access\User\AccessibleUser;
use Bitrix\Main\Access\User\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    private const NAMES = [1 => 'Anna'];

    public function getName(): string
    {
        return self::NAMES[$this->getUserId()] ?? '';
    }

    public function getRoles(): array
    {
        return [];
    }

    public function getPermission(string $permissionId): ?int
    {
        return null;
    }
}

function getUserLabel(AccessibleUser $user): string
{
    $name = $user->getName();

    return $name !== '' ? $name : 'user #' . $user->getUserId();
}

echo getUserLabel(DemoUserModel::createFromId(1)) . PHP_EOL;
echo getUserLabel(DemoUserModel::createFromId(0)) . PHP_EOL;
```

Код выведет `Anna` и `user #0`.

## Смотрите также

- [AccessibleUser::getUserId](get-user-id.md)
- [UserModel::getName](../user-model/get-name.md)
