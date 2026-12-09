---
title: Получить имя пользователя UserModel::getName
description: Метод UserModel::getName возвращает имя пользователя из свойства модели. Базовый класс заполняет имя только для пользователя с идентификатором 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::getName` возвращает имя пользователя из защищенного свойства `$name` модели. Базовый класс не загружает имя из базы данных, свойство заполняет наследник. Модели пользователя модулей `tasks`, `calendar`, `sender`, `stafftrack` и пользовательских полей `main` свойство не заполняют.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function getName(): string
```

## Возвращаемое значение

Метод возвращает строку из свойства `$name`. Для пользователя с идентификатором `0` метод записывает в свойство пустую строку и возвращает ее.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Идентификатор пользователя не `0`, а наследник не заполнил свойство `$name`. Метод пытается вернуть `null` при объявленном типе `string` |

## Примеры

**Пример.** Код объявляет модель, которая заполняет имя из ORM-класса [UserTable](../../../user-table/index.md), и выводит имя пользователя:

```php
<?php
use Bitrix\Main\Access\User\UserModel;
use Bitrix\Main\Text\HtmlFilter;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    public function getName(): string
    {
        if ($this->name === null && $this->userId > 0)
        {
            $user = UserTable::getRow([
                'select' => ['NAME'],
                'filter' => ['=ID' => $this->userId],
            ]);
            $this->name = (string)($user['NAME'] ?? '');
        }

        return parent::getName();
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

echo HtmlFilter::encode(DemoUserModel::createFromId(1)->getName());
```

Код выведет имя пользователя с идентификатором `1` или пустую строку, если имя не заполнено.

## Смотрите также

- [UserModel::getUserId](get-user-id.md)
- [UserTable](../../../user-table/index.md)
- [AccessibleUser::getName](../accessible-user/get-name.md)
