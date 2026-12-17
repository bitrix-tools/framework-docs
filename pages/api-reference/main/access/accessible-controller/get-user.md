---
title: Получить модель пользователя AccessibleController::getUser
description: Метод AccessibleController::getUser возвращает модель пользователя, для которого создан контроллер доступа. Правила и фильтры получают модель этим методом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleController::getUser` возвращает модель пользователя, для которого создан контроллер доступа. Базовые классы правил и фильтров [AbstractRule](../rule/abstract-rule/index.md) и [AbstractAccessFilter](../filter/abstract-access-filter/index.md) вызывают метод в конструкторе и сохраняют модель в свойстве `$user`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public function getUser(): AccessibleUser;
```

## Возвращаемое значение

Метод возвращает объект, который реализует интерфейс [AccessibleUser](../user/accessible-user/index.md).

## Особенности

Реализация [BaseAccessController::getUser](../base-access-controller/get-user.md) возвращает модель, которую защищенный метод наследника `loadUser` создал в конструкторе контроллера.

## Примеры

**Пример.** Функция проверяет, администратор ли пользователь контроллера. Код передает функции контроллер пользовательских полей модуля `main` для неавторизованного посетителя — пользователя с идентификатором `0`:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function isControllerUserAdmin(AccessibleController $controller): bool
{
    return $controller->getUser()->isAdmin();
}

var_export(isControllerUserAdmin(UserFieldAccessController::getInstance(0)));
```

Код выведет `false`: пользователь с идентификатором `0` не администратор.

## Смотрите также

- [AccessibleUser](../user/accessible-user/index.md)
- [BaseAccessController::getUser](../base-access-controller/get-user.md)
