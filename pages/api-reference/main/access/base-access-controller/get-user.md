---
title: Получить модель пользователя BaseAccessController::getUser
description: Метод BaseAccessController::getUser возвращает модель пользователя, для которого создан контроллер доступа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseAccessController::getUser` возвращает модель пользователя, для которого создан контроллер доступа. Базовые классы правил и фильтров `Bitrix\Main\Access\Rule\AbstractRule` и [AbstractAccessFilter](../filter/abstract-access-filter/index.md) получают модель этим методом в конструкторе.

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public function getUser(): AccessibleUser
```

## Возвращаемое значение

Метод возвращает объект, который реализует интерфейс [AccessibleUser](../user/accessible-user/index.md). Защищенный метод `loadUser` наследника создает модель в конструкторе контроллера. Обычно это наследник класса [UserModel](../user/user-model/index.md).

## Примеры

**Пример.** Код объявляет контроллер документов, получает контроллер для пользователя `1` и выводит идентификатор пользователя из модели:

```php
<?php
namespace
{
    require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';
}

namespace Demo\Access
{
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\BaseAccessController;
    use Bitrix\Main\Access\User\AccessibleUser;
    use Bitrix\Main\Access\User\UserModel;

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

    final class DocumentAccessController extends BaseAccessController
    {
        protected function loadItem(?int $itemId = null): ?AccessibleItem
        {
            return null;
        }

        protected function loadUser(int $userId): AccessibleUser
        {
            return DemoUserModel::createFromId($userId);
        }
    }
}

namespace
{
    use Demo\Access\DocumentAccessController;

    $controller = DocumentAccessController::getInstance(1);

    echo $controller->getUser()->getUserId();
}
```

Код выведет `1`.

## Смотрите также

- [BaseAccessController::getInstance](get-instance.md)
- [UserModel](../user/user-model/index.md)
