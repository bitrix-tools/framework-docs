---
title: Создать модель пользователя UserModel::createFromId
description: Метод UserModel::createFromId создает модель пользователя по идентификатору. Повторный вызов с тем же идентификатором возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::createFromId` создает объект модели пользователя и задает ему идентификатор методом [setUserId](set-user-id.md). Конструктор класса защищенный, поэтому снаружи класса модель создают этим методом. Вызывайте его у наследника, потому что метод создает объект того класса, у которого его вызвали.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public static function createFromId(int $userId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя. Значение `0` создает модель без пользователя, например для неавторизованного посетителя |

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали.

Метод хранит созданные объекты в статическом свойстве класса. Ключ хранения — имя класса и идентификатор пользователя. Повторный вызов с тем же идентификатором у того же класса возвращает тот же объект, а не новый. Данные, которые объект уже прочитал, например коды доступа, метод не обновляет.

## Примеры

**Пример.** Код создает модель пользователя дважды и проверяет, что метод вернул один объект:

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

$first = DemoUserModel::createFromId(1);
$second = DemoUserModel::createFromId(1);

echo $first === $second ? 'same object' : 'new object';
```

Код выведет `same object`.

## Смотрите также

- [UserModel::setUserId](set-user-id.md)
- [UserModel::getUserId](get-user-id.md)
- [AccessibleUser::createFromId](../accessible-user/create-from-id.md)
