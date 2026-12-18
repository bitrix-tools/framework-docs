---
title: Получить значение права AccessibleUser::getPermission
description: Метод AccessibleUser::getPermission возвращает значение права пользователя по идентификатору права. Что означают значения, решает реализация.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleUser::getPermission` возвращает значение права пользователя в подсистеме прав модуля. Правила проверки сравнивают значение с нужным уровнем или проверяют, что оно не пустое. Например, правила модуля `humanresources` сравнивают значение с константами своего словаря, а правила модуля `tasks` проверяют значение как логическое.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\User\AccessibleUser`:

```php
public function getPermission(string $permissionId): ?int;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `string` | Задает идентификатор права. Набор идентификаторов определяет модуль |

## Возвращаемое значение

Метод возвращает значение права целым числом или `null`. Что означают значения, решает реализация.

## Особенности

Класс [UserModel](../user-model/index.md) объявляет метод абстрактным, значение права возвращает наследник. Примеры реализаций — на странице [UserModel::getPermission](../user-model/get-permission.md).

Интерфейс [Bitrix\Main\UserField\Access\UserAccessibleInterface](../../../user-field/access/user-accessible-interface/index.md) расширяет `AccessibleUser` и добавляет в метод необязательный параметр `int $groupId = 0`. Модель пользовательских полей `Bitrix\Main\UserField\Access\Model\UserModel` называет его `$userFieldId` и передает в нем идентификатор пользовательского поля.

## Примеры

**Пример.** Функция разрешает изменять документ, если значение права `document_edit` не меньше единицы. Модель в примере выдает это право пользователю с идентификатором `1`. Код проверяет пользователей с идентификаторами `1` и `2`:

```php
<?php
use Bitrix\Main\Access\User\AccessibleUser;
use Bitrix\Main\Access\User\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserModel extends UserModel
{
    private const PERMISSIONS = [1 => ['document_edit' => 1]];

    public function getRoles(): array
    {
        return [];
    }

    public function getPermission(string $permissionId): ?int
    {
        return self::PERMISSIONS[$this->getUserId()][$permissionId] ?? null;
    }
}

function canEditDocument(AccessibleUser $user): bool
{
    return ($user->getPermission('document_edit') ?? 0) >= 1;
}

var_export(canEditDocument(DemoUserModel::createFromId(1)));
echo ' ';
var_export(canEditDocument(DemoUserModel::createFromId(2)));
```

Код выведет `true false`.

## Смотрите также

- [AccessibleUser::getRoles](get-roles.md)
- [UserModel::getPermission](../user-model/get-permission.md)
