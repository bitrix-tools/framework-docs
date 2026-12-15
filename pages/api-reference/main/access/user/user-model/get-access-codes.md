---
title: Получить коды доступа пользователя UserModel::getAccessCodes
description: Метод UserModel::getAccessCodes возвращает коды доступа пользователя — группы, отделы, группы соцсети и другие — для проверки прав.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::getAccessCodes` возвращает коды доступа пользователя. Код доступа — строка, которая обозначает пользователя, его группу, отдел или другое объединение, например `U1` или `G1`. Права в модулях выдают на коды доступа, поэтому наследники сопоставляют по ним роли пользователя.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function getAccessCodes(): array
```

## Возвращаемое значение

Метод возвращает массив строк. Для пользователя с идентификатором `0` метод возвращает пустой массив.

Метод собирает коды по шагам:

1. Читает коды пользователя через ORM-класс [Bitrix\Main\UserAccessTable](../../../user-access-table/index.md). Коды провайдера `imchat` метод пропускает.
2. Добавляет к каждому коду его сигнатуру — префикс и идентификатор без суффикса, если класс `Bitrix\Main\Access\AccessCode` распознает код. Например, к коду `SG5_K` метод добавит `SG5`. Сигнатуру возвращает метод [AccessCode::getSignature](../../access-code/get-signature.md). Повторы после этого шага метод убирает.
3. Добавляет код всех сотрудников `AE0`, если пользователь сотрудник. Метод считает сотрудником пользователя с заполненным полем `UF_DEPARTMENT`, если установлен модуль `intranet`. Повторы на этом шаге метод не проверяет.

Метод пропускает шаг 3, если подключается модуль `humanresources` и структура компании вместе с сотрудниками перенесена в него.

Метод собирает коды один раз и сохраняет результат в объекте модели.

## Примеры

**Пример.** Код выводит коды доступа пользователя через запятую:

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

echo implode(', ', DemoUserModel::createFromId(1)->getAccessCodes());
```

Состав кодов зависит от групп, отделов и других связей пользователя. Например, код выведет строку вида `G1, U1, AE0`. Код `AE0` появится, только если метод выполнил шаг 3.

## Смотрите также

- [UserModel::getRoles](get-roles.md)
- [UserModel::getUserDepartments](get-user-departments.md)
- [AccessibleUser::getAccessCodes](../accessible-user/get-access-codes.md)
