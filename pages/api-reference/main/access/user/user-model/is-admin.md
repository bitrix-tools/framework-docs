---
title: Проверить, администратор ли пользователь UserModel::isAdmin
description: Метод UserModel::isAdmin проверяет, входит ли пользователь модели в группу администраторов с идентификатором 1.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserModel::isAdmin` проверяет, входит ли пользователь модели в группу с идентификатором `1` — «Администраторы».

Сигнатура метода в классе `Bitrix\Main\Access\User\UserModel`:

```php
public function isAdmin(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если среди групп пользователя есть группа `1`. Иначе метод возвращает `false`. Для пользователя с идентификатором `0` метод возвращает `false` и не запрашивает группы.

Метод берет группы из двух источников:

- для текущего пользователя — из метода [CurrentUser::getUserGroups](../../../engine/current-user/get-user-groups.md), то есть из данных авторизации в сессии,
- для другого пользователя — из метода `CUser::GetUserGroup`, который читает активные группы пользователя из базы данных и кеширует их до конца запроса.

Метод проверяет группы один раз и сохраняет результат в объекте модели.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код проверяет, администратор ли пользователь с идентификатором `1`:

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

  echo DemoUserModel::createFromId(1)->isAdmin() ? 'admin' : 'not admin';
  ```

  Код выведет `admin`, если пользователь с идентификатором `1` входит в группу администраторов.

- Классический API

  **Пример.** Код проверяет группы пользователя через `CUser::GetUserGroup`, как метод `isAdmin` проверяет любого пользователя, кроме текущего:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  echo in_array(1, CUser::GetUserGroup(1)) ? 'admin' : 'not admin';
  ```

{% endlist %}

## Смотрите также

- [CurrentUser::isAdmin](../../../engine/current-user/is-admin.md)
- [UserModel::getAccessCodes](get-access-codes.md)
- [AccessibleUser::isAdmin](../accessible-user/is-admin.md)
