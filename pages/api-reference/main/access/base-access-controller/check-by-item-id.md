---
title: Проверить право по идентификатору объекта BaseAccessController::checkByItemId
description: Метод BaseAccessController::checkByItemId загружает модель объекта по идентификатору и проверяет право пользователя контроллера на действие с ней.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseAccessController::checkByItemId` проверяет право пользователя контроллера на действие с объектом по его идентификатору. Метод загружает модель объекта защищенным методом `loadItem` наследника и передает ее в метод [check](check.md).

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public function checkByItemId(string $action, ?int $itemId = null, $params = null): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Строка действия, например `document_edit`. По строке контроллер находит класс правила |
| itemId | `?int` | Идентификатор объекта. Метод передает его в `loadItem` наследника. По умолчанию — `null` |
| params | `mixed` | Данные для правила. Метод передает их в [check](check.md) без изменений. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\UnknownActionException` | Фабрика правил не нашла правило для строки действия. [Фабрика по умолчанию](../rule/factory/rule-controller-factory/create-from-action.md) не находит правило, если класса нет или он не реализует интерфейс [RuleInterface](../rule/rule-interface/index.md) |

## Особенности

- Метод `loadItem` наследника решает, какую модель вернуть для `null` или для идентификатора, которого нет. Например, наследник может вернуть `null` или модель нового объекта.
- Метод вызывает `loadItem` при каждом вызове и раньше, чем ищет правило. Если нужно проверить несколько действий с одним объектом, загрузите модель один раз и передайте ее в [check](check.md) или [batchCheck](batch-check.md).

## Примеры

**Пример.** Код объявляет контроллер документов с правилом `document_edit`, получает контроллер для пользователя `1` и проверяет право изменить документы `10` и `11`. Владелец документа `10` — пользователь `1`, документа `11` — пользователь `2`:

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

    $controller = DocumentAccessController::getInstance(1);

    var_export($controller->checkByItemId('document_edit', 10));
    echo ' ';
    var_export($controller->checkByItemId('document_edit', 11));
}
```

Код выведет `true false`.

## Смотрите также

- [BaseAccessController::check](check.md)
- [BaseAccessController::can](can.md)
- [AccessibleItem](../accessible-item/index.md)
