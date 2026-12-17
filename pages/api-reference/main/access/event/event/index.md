---
title: Event — событие проверки прав
description: Класс Bitrix\Main\Access\Event\Event отправляет обработчикам событие проверки права и собирает их решения. Метод isAccess объединяет ответы обработчиков, и один запрет отменяет разрешения остальных.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Event`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Контроллер доступа создает `Event` в защищенном методе [BaseAccessController::sendEvent](../../base-access-controller/index.md): событие `onBeforeCheck` уходит обработчикам перед проверкой права, событие `onAfterCheck` — после нее. Обработчик получает объект `Event` и возвращает [EventResult](../event-result/index.md) с решением о доступе.

Событие позволяет изменить ответ правила, не заменяя класс правила. Например, обработчик запрещает действие с отдельной записью. Итог собирает метод [isAccess](is-access.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [isAccess](is-access.md) | Объединяет решения обработчиков в один ответ | |

## Параметры события

Метод `sendEvent` передает параметры массивом в конструктор события. Обработчик читает их методом `getParameter`:

| Параметр | Тип | Описание |
| --- | --- | --- |
| `user` | `Bitrix\Main\Access\User\AccessibleUser` | Модель пользователя, для которого контроллер проверяет право |
| `item` | `?Bitrix\Main\Access\AccessibleItem` | Модель объекта или `null`, если проверка идет без объекта |
| `action` | `string` | Строка действия, для которого проверяется право |
| `params` | `mixed` | Данные, которые получил метод `check` |
| `isAccess` | `?bool` | Ответ правила для события `onAfterCheck`. Для `onBeforeCheck` параметр равен `null` |

## Наследование

Класс наследует [Bitrix\Main\Event](../../../event/index.md). Конструктор, отправку события и чтение результатов класс получает от базового класса и не переопределяет, поэтому унаследованные методы описаны на странице базового класса.

## Как подписаться

Событие отправляется в модуле, который задан полным именем класса контроллера: `sendEvent` создает `Event` с первым аргументом `static::class`. Обработчик регистрируют на класс контроллера, а не на класс `Event` и не на строку `main`. Имя события — `onBeforeCheck` или `onAfterCheck`, это значения констант `EventDictionary::EVENT_ON_BEFORE_CHECK` и `EventDictionary::EVENT_ON_AFTER_CHECK`.

```php
EventManager::getInstance()->addEventHandler(
    DocumentAccessController::class,
    'onBeforeCheck',
    static function (Event $event)
    {
        // ...
    }
);
```

## Примеры

**Пример.** Код объявляет контроллер документов с правилом `document_edit`, которое разрешает действие. Затем код подписывает на событие `onBeforeCheck` два обработчика: первый разрешает доступ, второй запрещает действие с документом `10`. Проверка возвращает `false`, потому что запрет одного обработчика отменяет разрешение другого:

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
        private int $id;

        public static function createFromId(int $itemId): AccessibleItem
        {
            $model = new self();
            $model->id = $itemId;

            return $model;
        }

        public function getId(): int
        {
            return $this->id;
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

    final class DocumentEditRule extends AbstractRule
    {
        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return true;
        }
    }
}

namespace
{
    use Bitrix\Main\Access\Event\Event;
    use Bitrix\Main\Access\Event\EventResult;
    use Bitrix\Main\EventManager;
    use Demo\Access\DocumentAccessController;

    $controller = new DocumentAccessController(1);

    // первый обработчик разрешает действие
    EventManager::getInstance()->addEventHandler(
        DocumentAccessController::class,
        'onBeforeCheck',
        static function (Event $event)
        {
            return (new EventResult(EventResult::SUCCESS))->allowAccess();
        }
    );

    // второй обработчик запрещает действие с документом 10
    EventManager::getInstance()->addEventHandler(
        DocumentAccessController::class,
        'onBeforeCheck',
        static function (Event $event)
        {
            $item = $event->getParameter('item');
            if ($item === null || $item->getId() !== 10)
            {
                return null;
            }

            return (new EventResult(EventResult::SUCCESS))->forbidAccess();
        }
    );

    var_export($controller->checkByItemId('document_edit', 10));
    echo PHP_EOL;
}
```

Код выведет `false`.

## Смотрите также

- [EventResult](../event-result/index.md)
- [BaseAccessController](../../base-access-controller/index.md)
- [BaseAccessController::check](../../base-access-controller/check.md)
