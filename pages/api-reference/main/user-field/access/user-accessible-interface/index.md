---
title: UserAccessibleInterface — пользователь для прав на пользовательские поля
description: Интерфейс Bitrix\Main\UserField\Access\UserAccessibleInterface описывает пользователя, для которого подсистема прав пользовательских полей проверяет права на поля. Расширяет AccessibleUser и добавляет в getPermission идентификатор поля.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `UserAccessibleInterface` описывает пользователя, для которого подсистема прав пользовательских полей проверяет права на поля. Контроллер `UserFieldAccessController` создает такую модель в защищенном методе `loadUser`, а модель `UserFieldModel` принимает ее в методах `getPermission` и `getPermissions`.

Если код проверяет права на пользовательские поля, принимайте пользователя с этим интерфейсом, а не с конкретной моделью. Так же устроены контроллеры и правила доступа, которые принимают [AccessibleUser](../../../access/user/accessible-user/index.md).

Интерфейс расширяет [AccessibleUser](../../../access/user/accessible-user/index.md). Кроме собственного метода `getPermission` с идентификатором поля, доступны методы базового интерфейса.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| `getPermission` | Возвращает значение права пользователя для пользовательского поля. Второй параметр — идентификатор поля | |

## Наследование

Интерфейс расширяет [AccessibleUser](../../../access/user/accessible-user/index.md) и меняет сигнатуру метода [getPermission](../../../access/user/accessible-user/get-permission.md). У родителя один параметр, здесь добавлен необязательный `int $groupId = 0`. Требования к модели пользователя остаются прежними, унаследованные методы работают как в базовом интерфейсе.

## Реализации

В модуле `main` интерфейс реализует класс:

| Класс | Модуль | Собственные методы |
| --- | --- | --- |
| `Bitrix\Main\UserField\Access\Model\UserModel` | `main` | Нет собственных методов. Реализует абстрактные `getPermission` и `getRoles` класса `Bitrix\Main\Access\User\UserModel`, остальные методы наследует |

Второй параметр метода `getPermission` класс `UserModel` называет `$userFieldId` и ожидает в нем идентификатор пользовательского поля. Значение права метод возвращает из набора, который загружает приватный метод `getPermissions` для этого поля. Если в наборе нет такого идентификатора права, метод возвращает `null`.

{% note warning "" %}

Набор прав метод `getPermissions` запрашивает с фильтром по полю `ROLE_ID`, которого нет в ORM-классе [Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable](../permission/user-field-permission-table/index.md). Вызов `getPermission` на чистом кеше завершается исключением `Bitrix\Main\SystemException`. Повторный вызов возвращает `null`, потому что пустой набор уже записан в свойство модели.

{% endnote %}

Второй класс подсистемы, `Bitrix\Main\UserField\Access\Model\UserFieldModel`, интерфейс не реализует, а принимает пользователя с ним. Методы `getPermission` и `getPermissions` этого класса перебирают коды доступа пользователя и возвращают наибольшее значение права, `0` — если права нет. Таблицу прав класс читает целиком и кеширует на час.

## Примеры

**Пример.** Код создает модель пользователя через реализацию `UserModel` и запрашивает у нее значение права `1` для поля с идентификатором `0`. Исключение перехвачено, чтобы показать сообщение:

```php
<?php
use Bitrix\Main\UserField\Access\Model\UserModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$user = UserModel::createFromId(1);

try
{
    var_export($user->getPermission('1'));
}
catch (\Throwable $e)
{
    echo get_class($e), ': ', $e->getMessage();
}
```

Код выведет:

```text
Bitrix\Main\SystemException: Unknown field definition `ROLE_ID` (ROLE_ID) for \Bitrix\Main\UserField\Access\Permission\UserFieldPermission Entity.
```

Исключение возникает при загрузке набора прав, до проверки идентификатора права. Значение права по кодам доступа пользователя возвращает `UserFieldModel::getPermission`: если права нет, метод возвращает `0`.

## Смотрите также

- [AccessibleUser](../../../access/user/accessible-user/index.md)
- [AccessibleUser::getPermission](../../../access/user/accessible-user/get-permission.md)
- [UserModel](../../../access/user/user-model/index.md)
