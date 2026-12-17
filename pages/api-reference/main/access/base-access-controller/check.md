---
title: Проверить право для модели объекта BaseAccessController::check
description: Метод BaseAccessController::check проверяет право пользователя контроллера на действие с моделью объекта через класс правила и события onBeforeCheck и onAfterCheck.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseAccessController::check` проверяет право пользователя контроллера на действие с моделью объекта. Метод находит класс правила по строке действия, отправляет события до и после проверки и возвращает ответ правила или обработчика события.

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public function check(string $action, ?AccessibleItem $item = null, $params = null): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Строка действия, например `document_edit`. По строке контроллер находит класс правила |
| item | `?Bitrix\Main\Access\AccessibleItem` | Модель объекта, с которым выполняется действие. Метод передает ее правилу и обработчикам событий. По умолчанию — `null` |
| params | `mixed` | Данные для правила. Метод передает их правилу и обработчикам событий без изменений. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Exception\UnknownActionException` | Фабрика правил не нашла правило для строки действия. [Фабрика по умолчанию](../rule/factory/rule-controller-factory/create-from-action.md) не находит правило, если класса нет или он не реализует интерфейс [RuleInterface](../rule/rule-interface/index.md). Метод выбрасывает исключение раньше, чем отправляет события |

## Особенности

Метод проверяет право в таком порядке:

1. Создает объект правила методом [createFromAction](../rule/factory/rule-controller-factory/create-from-action.md) фабрики из защищенного свойства `$ruleFactory`. Если фабрика вернула `null`, выбрасывает `UnknownActionException`.
2. Отправляет событие `onBeforeCheck`. Если обработчики разрешили или запретили действие, возвращает их ответ. В этом случае метод не вызывает правило и не отправляет событие `onAfterCheck`.
3. Вызывает метод правила `execute($item, $params)`.
4. Отправляет событие `onAfterCheck`. Если обработчики разрешили или запретили действие, возвращает их ответ вместо ответа правила.

### Параметры событий

Вместо идентификатора модуля события несут полное имя класса контроллера, у которого вызван метод. Поэтому при подписке методом `EventManager::addEventHandler` первым аргументом передают имя класса контроллера, например `DocumentAccessController::class`. Обработчик получает объект [Bitrix\Main\Access\Event\Event](../event/event/index.md) с параметрами:

- `user` — модель пользователя контроллера,
- `item` — модель объекта из аргумента `item`,
- `action` — строка действия,
- `params` — данные из аргумента `params`,
- `isAccess` — `null` в событии `onBeforeCheck`, ответ правила в событии `onAfterCheck`.

Чтобы разрешить или запретить действие, обработчик возвращает объект [Bitrix\Main\Access\Event\EventResult](../event/event-result/index.md) с типом `EventResult::SUCCESS`, у которого вызван `allowAccess()` или `forbidAccess()`.

### Как метод учитывает ответы обработчиков

Метод берет только ответы класса [Bitrix\Main\Access\Event\EventResult](../event/event-result/index.md) с типом `EventResult::SUCCESS`, у которых вызван `allowAccess()` или `forbidAccess()`. Остальные ответы метод пропускает. Если подходящих ответов несколько, метод разрешает действие, только если его разрешили все обработчики. Если подходящих ответов нет, метод возвращает ответ правила.

## Примеры

**Пример.** Код объявляет контроллер документов с правилом `document_edit` и проверяет право пользователя `1` изменить документ `10`. Затем код проверяет действие без правила и добавляет обработчик `onBeforeCheck`, который запрещает любое действие с документом `10`, и повторяет проверку:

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
    use Bitrix\Main\Access\Event\Event;
    use Bitrix\Main\Access\Event\EventResult;
    use Bitrix\Main\Access\Exception\UnknownActionException;
    use Bitrix\Main\EventManager;
    use Demo\Access\DocumentAccessController;
    use Demo\Access\DocumentModel;

    $controller = DocumentAccessController::getInstance(1);
    $document = DocumentModel::createFromId(10);

    // правило разрешает владельцу изменить документ
    var_export($controller->check('document_edit', $document));
    echo ' ';

    // для действия document_delete класса правила нет
    try
    {
        $controller->check('document_delete', $document);
    }
    catch (UnknownActionException $exception)
    {
        echo $exception->getMessage() . ' ';
    }

    // обработчик запрещает любое действие с документом 10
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

    var_export($controller->check('document_edit', $document));
}
```

Код выведет `true Unknown action document_delete false`.

## Смотрите также

- [BaseAccessController::checkByItemId](check-by-item-id.md)
- [BaseAccessController::batchCheck](batch-check.md)
- [AccessibleItem](../accessible-item/index.md)
- [RuleControllerFactory::createFromAction](../rule/factory/rule-controller-factory/create-from-action.md)
