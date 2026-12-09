---
title: Проверить право на действие AbstractRule::execute
description: Абстрактный метод AbstractRule::execute решает, разрешено ли пользователю действие с объектом. Метод реализует наследник, а вызывает контроллер доступа при проверке права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractRule::execute` решает, разрешено ли пользователю действие с объектом. Метод абстрактный: его реализует класс правила, а вызывает контроллер доступа в методе [BaseAccessController::check](../../base-access-controller/check.md).

Сигнатура метода в классе `Bitrix\Main\Access\Rule\AbstractRule`:

```php
abstract public function execute(?AccessibleItem $item = null, $params = null): bool;
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| item | `?Bitrix\Main\Access\AccessibleItem` | Модель объекта, с которым выполняется действие. Контроллер передает модель из аргумента метода `check` или модель, которую метод `checkByItemId` загрузил методом `loadItem`. По умолчанию — `null` |
| params | `mixed` | Данные для правила. Контроллер передает их из своего метода `check` без изменений. По умолчанию — `null` |

## Возвращаемое значение

Реализация возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Особенности

- Модель объекта может быть `null`. Например, метод `BaseAccessController::check` можно вызвать без модели, а `checkByItemId` передает правилу результат метода контроллера `loadItem`, который может вернуть `null`. Прежде чем вызывать методы модели, проверьте ее класс через `instanceof`.
- С [фабрикой правил по умолчанию](../factory/rule-controller-factory/index.md) контроллер `BaseAccessController` создает новый объект правила при каждой проверке, еще до события `onBeforeCheck`. Данные, которые правило сохранило в свойствах объекта, при следующей проверке недоступны.
- Контроллер вызывает `execute` не всегда. Если обработчики события `onBeforeCheck` разрешили или запретили действие, контроллер возвращает их ответ без вызова правила. Ответ правила могут заменить обработчики события `onAfterCheck`. Подробнее — на странице метода [BaseAccessController::check](../../base-access-controller/check.md).

## Примеры

**Пример.** Код объявляет контроллер документов и два правила. Правило `document_edit` разрешает изменить документ его владельцу. Правило `document_delete` проверяет действие `document_edit` через контроллер и запрещает удаление, если в параметрах передан признак `locked`. Затем код трижды проверяет удаление документа `10`: пользователем `1` с признаком `locked`, им же без признака и пользователем `2`:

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

    final class DocumentDeleteRule extends AbstractRule
    {
        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            if (!empty($params['locked']))
            {
                return false;
            }

            return $this->controller->check('document_edit', $item, $params);
        }
    }
}

namespace
{
    use Demo\Access\DocumentAccessController;

    var_export(DocumentAccessController::can(1, 'document_delete', 10, ['locked' => true]));
    echo ' ';
    var_export(DocumentAccessController::can(1, 'document_delete', 10));
    echo ' ';
    var_export(DocumentAccessController::can(2, 'document_delete', 10));
}
```

Код выведет `false true false`.

Пример объявляет все классы в одном файле, чтобы его можно было запустить целиком.

## Смотрите также

- [BaseAccessController::check](../../base-access-controller/check.md)
- [AccessibleItem](../../accessible-item/index.md)
- [UserModel::getUserId](../../user/user-model/get-user-id.md)
