---
title: AccessibleItem — объект для проверки прав
description: Интерфейс Bitrix\Main\Access\AccessibleItem описывает объект, доступ к которому проверяет контроллер доступа. Реализация создает объект по идентификатору и возвращает идентификатор методом getId.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessibleItem` реализует объект, доступ к которому проверяет контроллер доступа: документ, почтовый ящик, приложение, пользовательское поле. Контроллер доступа — класс с интерфейсом [AccessibleController](../accessible-controller/index.md), обычно наследник [BaseAccessController](../base-access-controller/index.md). Пользователя для той же проверки описывает интерфейс [AccessibleUser](../user/accessible-user/index.md), основа для модели пользователя — класс [UserModel](../user/user-model/index.md).

Контроллер принимает объект в методах `check`, `batchCheck` и `checkByItemId`, правило проверки — в методе `execute`.

В модуле `main` интерфейс реализует модель пользовательского поля `Bitrix\Main\UserField\Access\Model\UserFieldModel`. Свои реализации есть, например, у модулей `tasks`, `calendar`, `mail`, `catalog` и `rest`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromId](create-from-id.md) | Создает объект по идентификатору. Статический метод | |
| [getId](get-id.md) | Возвращает идентификатор объекта | |

## Как подключить свой объект к проверке прав

Реализуйте интерфейс в классе объекта и создавайте объект в методе `loadItem` вашего контроллера. Метод `loadItem` объявлен в `BaseAccessController` как `abstract protected`:

```php
abstract protected function loadItem(?int $itemId = null): ?AccessibleItem;
```

Контроллер ищет класс правила по имени действия: для действия `document_view` и контроллера из пространства имен `Demo\Access` это класс `Demo\Access\Rule\DocumentViewRule`. Если класса нет или он не реализует интерфейс [RuleInterface](../rule/rule-interface/index.md), метод `check` бросает исключение `Bitrix\Main\Access\Exception\UnknownActionException`.

**Пример.** Код объявляет объект документа, модель пользователя, контроллер и правило просмотра. Правило разрешает просмотр документов из списка открытых и администратору. Код проверяет права неавторизованного посетителя на два документа:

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

    final class DocumentItem implements AccessibleItem
    {
        private int $id = 0;

        private function __construct()
        {
        }

        public static function createFromId(int $itemId): self
        {
            $item = new self();
            $item->id = $itemId;

            return $item;
        }

        public function getId(): int
        {
            return $this->id;
        }
    }

    final class DocumentUserModel extends UserModel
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
            return $itemId ? DocumentItem::createFromId($itemId) : null;
        }

        protected function loadUser(int $userId): AccessibleUser
        {
            return DocumentUserModel::createFromId($userId);
        }
    }
}

namespace Demo\Access\Rule
{
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\Rule\AbstractRule;

    final class DocumentViewRule extends AbstractRule
    {
        private const PUBLIC_IDS = [7, 8];

        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            if ($item === null)
            {
                return false;
            }

            return $this->user->isAdmin() || in_array($item->getId(), self::PUBLIC_IDS, true);
        }
    }
}

namespace
{
    use Demo\Access\DocumentAccessController;
    use Demo\Access\DocumentItem;

    $controller = DocumentAccessController::getInstance(0);

    var_dump($controller->check('document_view', DocumentItem::createFromId(7)));
    var_dump($controller->checkByItemId('document_view', 3));
}
```

Если обработчики событий `onBeforeCheck` и `onAfterCheck` не меняют результат, код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [AccessibleController](../accessible-controller/index.md)
- [AccessibleUser](../user/accessible-user/index.md)
- [UserModel](../user/user-model/index.md)
- [Права доступа к задачам](../../../../modules/tasks/permissions.md)
