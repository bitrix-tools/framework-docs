---
title: Проверить несколько действий BaseAccessController::batchCheck
description: Метод BaseAccessController::batchCheck проверяет несколько действий с одной моделью объекта и возвращает ответ по каждому действию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseAccessController::batchCheck` проверяет несколько действий с одной моделью объекта. Для каждого действия метод вызывает [check](check.md) и собирает ответы в массив.

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public function batchCheck(array $request, AccessibleItem $item): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | `array` | Действия для проверки. Ключ — строка действия, значение — данные для правила, которые метод передает в [check](check.md) как `params` |
| item\* | `Bitrix\Main\Access\AccessibleItem` | Модель объекта, с которым выполняются действия. В отличие от [check](check.md), `null` передать нельзя |

## Возвращаемое значение

Метод возвращает массив с теми же ключами, что у `request`. Значение — `true`, если действие разрешено, и `false`, если запрещено.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\UnknownActionException` | Фабрика правил не нашла правило для одной из строк действия. [Фабрика по умолчанию](../rule/factory/rule-controller-factory/create-from-action.md) не находит правило, если класса нет или он не реализует интерфейс [RuleInterface](../rule/rule-interface/index.md). Метод прерывает проверку и не возвращает ответы по уже проверенным действиям |

## Особенности

Метод проверяет действия по очереди в порядке ключей `request`. Для каждого действия метод [check](check.md) отправляет события проверки, поэтому обработчики событий могут изменить ответ по любому действию.

## Примеры

**Пример.** Код объявляет контроллер документов с правилами `document_read` и `document_edit` и проверяет оба действия пользователя `1` с документом `11`. Читать документ может любой пользователь, изменять — только владелец. Владелец документа `11` — пользователь `2`:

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

    final class DocumentReadRule extends AbstractRule
    {
        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return $item instanceof DocumentModel;
        }
    }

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
    use Demo\Access\DocumentModel;

    $controller = DocumentAccessController::getInstance(1);

    $result = $controller->batchCheck(
        [
            'document_read' => null,
            'document_edit' => null,
        ],
        DocumentModel::createFromId(11)
    );

    echo json_encode($result);
}
```

Код выведет `{"document_read":true,"document_edit":false}`.

## Смотрите также

- [BaseAccessController::check](check.md)
- [AccessibleItem](../accessible-item/index.md)
