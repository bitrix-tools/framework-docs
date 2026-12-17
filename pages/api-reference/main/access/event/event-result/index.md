---
title: EventResult — решение обработчика о доступе
description: Класс Bitrix\Main\Access\Event\EventResult хранит решение обработчика события проверки прав — разрешить или запретить доступ. Контроллер доступа учитывает решение в методах check, checkByItemId и batchCheck.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Event`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Обработчик событий `onBeforeCheck` и `onAfterCheck` возвращает объект `EventResult`, чтобы разрешить или запретить действие с объектом. События отправляет контроллер доступа в методе [check](../../base-access-controller/check.md).

Класс наследует [Bitrix\Main\EventResult](../../../event-result/index.md) и получает от базового класса конструктор и методы чтения результата. Своими методами класс задает только решение о доступе.

Решение действует, если у результата тип `EventResult::SUCCESS`. Ответ до проверки заменяет ответ правила целиком, ответ после проверки меняет его.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [allowAccess](allow-access.md) | Записывает решение о разрешении доступа и возвращает объект результата | |
| [forbidAccess](forbid-access.md) | Записывает решение о запрете доступа и возвращает объект результата | |
| [isAccess](is-access.md) | Возвращает записанное решение или `null` | |

## Наследование

Конструктор и методы чтения результата класс получает от [Bitrix\Main\EventResult](../../../event-result/index.md). Наследник их не переопределяет.

| Метод базового класса | Описание |
| --- | --- |
| [__construct](../../../event-result/construct.md) | Создает результат с типом, данными, кодом модуля и обработчиком |
| [getType](../../../event-result/get-type.md) | Возвращает тип результата |
| [getParameters](../../../event-result/get-parameters.md) | Возвращает данные результата |
| [getModuleId](../../../event-result/get-module-id.md) | Возвращает код модуля обработчика |
| [getHandler](../../../event-result/get-handler.md) | Возвращает значение параметра `handler` конструктора |

Ответы собирает класс [Bitrix\Main\Access\Event\Event](../event/index.md) в методе `isAccess`. Он берет только ответы класса `EventResult` с типом `EventResult::SUCCESS`, пропускает ответы без решения и объединяет остальные по «и». Поэтому один запрет перевешивает разрешения других обработчиков.

## Примеры

**Пример.** Код объявляет контроллер документов с правилом `document_edit` и проверяет право пользователя `1` изменить документ `10`. Затем код подписывает обработчик `onBeforeCheck` на класс контроллера и повторяет проверку. Обработчик запрещает любое действие с документом `10`:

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

    // правило разрешает действие
    var_export($controller->checkByItemId('document_edit', 10));
    echo PHP_EOL;

    // обработчик запрещает действие с документом 10
    EventManager::getInstance()->addEventHandler(
        DocumentAccessController::class,
        'onBeforeCheck',
        function (Event $event)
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

Код выведет:

```text
true
false
```

## Смотрите также

- [BaseAccessController::check](../../base-access-controller/check.md)
- [AbstractRule](../../rule/abstract-rule/index.md)
- [AccessibleItem](../../accessible-item/index.md)
- [Bitrix\Main\EventResult](../../../event-result/index.md)
