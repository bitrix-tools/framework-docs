---
title: Проверить право по идентификаторам пользователя и объекта BaseAccessController::can
description: Статический метод BaseAccessController::can проверяет право пользователя на действие с объектом по идентификаторам пользователя и объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `BaseAccessController::can` проверяет, может ли пользователь выполнить действие с объектом. Метод получает контроллер для пользователя методом [getInstance](get-instance.md) и вызывает у него [checkByItemId](check-by-item-id.md).

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public static function can($userId, string $action, $itemId = null, $params = null): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `mixed` | Идентификатор пользователя, чье право нужно проверить. Метод приводит значение к `int` |
| action\* | `string` | Строка действия, например `document_edit`. По строке контроллер находит класс правила |
| itemId | `mixed` | Идентификатор объекта. Метод приводит значение к `int`. По умолчанию — `null` |
| params | `mixed` | Данные для правила. Метод передает их правилу без изменений. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\UnknownActionException` | Фабрика правил не нашла правило для строки действия. [Фабрика по умолчанию](../rule/factory/rule-controller-factory/create-from-action.md) не находит правило, если класса нет или он не реализует интерфейс [RuleInterface](../rule/rule-interface/index.md) |

## Особенности

- Метод приводит `itemId` к `int` до вызова [checkByItemId](check-by-item-id.md). Значение `null` превращается в `0`, и защищенный метод `loadItem` наследника получает `0`, а не `null`.
- Метод загружает модель объекта раньше, чем ищет правило. Поэтому метод вызывает `loadItem` наследника и для строки действия, у которой нет правила.
- Метод работает с тем же объектом контроллера, который возвращает [getInstance](get-instance.md) для этого пользователя.

## Примеры

**Пример.** Код объявляет контроллер документов с правилом `document_edit` и проверяет право пользователей `1` и `2` изменить документ `10`. Владелец документа `10` — пользователь `1`:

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

    final class DocumentModel implements AccessibleItem
    {
        // владельцы документов: идентификатор документа => идентификатор пользователя
        private const OWNERS = [10 => 1, 11 => 2];

        private int $id = 0;
        private int $ownerId = 0;

        public static function createFromId(int $itemId): AccessibleItem
        {
            $model = new self();
            $model->id = $itemId;
            $model->ownerId = self::OWNERS[$itemId] ?? 0;

            return $model;
        }

        public function getId(): int
        {
            return $this->id;
        }

        public function getOwnerId(): int
        {
            return $this->ownerId;
        }
    }

    final class DocumentAccessController extends BaseAccessController
    {
        protected function loadItem(?int $itemId = null): ?AccessibleItem
        {
            return $itemId ? DocumentModel::createFromId($itemId) : null;
        }

        protected function loadUser(int $userId): AccessibleUser
        {
            return DemoUserModel::createFromId($userId);
        }
    }
}

namespace Demo\Access\Rule
{
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\Rule\AbstractRule;
    use Demo\Access\DocumentModel;

    final class DocumentEditRule extends AbstractRule
    {
        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return $item instanceof DocumentModel
                && $item->getOwnerId() === $this->user->getUserId();
        }
    }
}

namespace
{
    use Demo\Access\DocumentAccessController;

    var_export(DocumentAccessController::can(1, 'document_edit', 10));
    echo ' ';
    var_export(DocumentAccessController::can(2, 'document_edit', 10));
}
```

Код выведет `true false`.

## Смотрите также

- [BaseAccessController::checkByItemId](check-by-item-id.md)
- [BaseAccessController::check](check.md)
- [Права доступа к задачам](../../../../modules/tasks/permissions.md)
