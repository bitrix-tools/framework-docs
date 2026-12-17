---
title: Создать правило доступа по действию RuleFactory::createFromAction
description: Метод RuleFactory::createFromAction объявляет контракт фабрики правил доступа — вернуть правило для действия и объекта контроллера прав либо null, если правила нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод объявлен в интерфейсе, тела у него нет. Контракт задает, что реализация получает строку действия и объект контроллера прав и возвращает объект правила доступа либо `null`. Контроллер [BaseAccessController](../../base-access-controller/index.md) объявляет свойство `$ruleFactory` с типом `RuleFactory` и создает `RuleControllerFactory` в конструкторе, наследник может присвоить свойству свою реализацию. Метод [check](../../base-access-controller/check.md) вызывает `createFromAction`, а при `null` сообщает о неизвестном действии исключением `UnknownActionException`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Rule\RuleFactory`:

```php
public function createFromAction(string $actionName, AccessibleController $controller): ?RuleInterface;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| actionName\* | `string` | Задает действие, для которого нужно правило, например `document_read`. Значение использует реализация |
| controller\* | `Bitrix\Main\Access\AccessibleController` | Задает объект контроллера прав. Реализация по умолчанию берет у его класса пространство имен, а объект передает в конструктор правила |

## Возвращаемое значение

Метод возвращает объект класса, который реализует интерфейс [RuleInterface](../rule-interface/index.md), либо `null`. Возможность вернуть `null` объявлена в сигнатуре через тип `?RuleInterface`. Что именно проверяет правило, задает его класс, а результат проверки возвращает метод [RuleInterface::execute](../rule-interface/execute.md).

Реализация по умолчанию возвращает `null` в двух случаях. Если класса правила нет или если класс не реализует интерфейс [RuleInterface](../rule-interface/index.md), метод возвращает `null`. В остальных случаях он создает объект класса правила и передает контроллер в конструктор.

## Как реализация по умолчанию выбирает класс

Интерфейс не задает способ, которым реализация выбирает класс правила. Дальше описано поведение реализации по умолчанию — `Bitrix\Main\Access\Rule\Factory\RuleControllerFactory`.

1. Имя класса фабрика строит из строки действия. Строку она делит по символу `_`, каждую часть приводит к нижнему регистру с заглавной первой буквой, склеивает части и добавляет суффикс `Rule`.
2. Класс фабрика ищет в пространстве имен `<пространство имен класса контроллера>\Rule`. Для контроллера `Demo\Access\DocumentAccessController` и действия `document_read` она ищет класс `Demo\Access\Rule\DocumentReadRule`.
3. Наличие класса фабрика проверяет функцией `class_exists`, поэтому срабатывает автозагрузка.
4. Объект правила фабрика создает при каждом вызове заново и передает в конструктор объект контроллера.

## Если правила для действия нет

`createFromAction` не сообщает об ошибке: отсутствие правила — штатный ответ `null`. Решает вызывающий код. Контроллер [BaseAccessController](../../base-access-controller/index.md) в методе [check](../../base-access-controller/check.md) при `null` бросает `Bitrix\Main\Access\Exception\UnknownActionException` и выполняет правило только при полученном объекте. Метод `batchCheck` вызывает `check` для каждого действия запроса, поэтому неизвестное действие в пакете тоже приводит к исключению.

## Примеры

**Пример.** Код объявляет контроллер и правило для действия `document_read` в пространстве имен `Rule`, затем создает фабрику по умолчанию и запрашивает у нее правила для двух действий:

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
        public function __construct(int $userId)
        {
            $this->setUserId($userId);
        }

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
            return new DemoUserModel($userId);
        }
    }
}

namespace Demo\Access\Rule
{
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\Rule\AbstractRule;

    final class DocumentReadRule extends AbstractRule
    {
        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return true;
        }
    }
}

namespace
{
    use Bitrix\Main\Access\Rule\Factory\RuleControllerFactory;
    use Demo\Access\DocumentAccessController;

    $controller = new DocumentAccessController(1);
    $factory = new RuleControllerFactory();

    $rule = $factory->createFromAction('document_read', $controller);
    echo get_class($rule), PHP_EOL;

    var_export($factory->createFromAction('document_edit', $controller));
}
```

Код выведет:

```text
Demo\Access\Rule\DocumentReadRule
NULL
```

Для действия `document_edit` фабрика искала класс `Demo\Access\Rule\DocumentEditRule`, которого нет, и вернула `null`.

## Смотрите также

- [RuleInterface](../rule-interface/index.md)
- [RuleFactory](index.md)
- [RuleControllerFactory: createFromAction](../factory/rule-controller-factory/create-from-action.md)
- [BaseAccessController::check](../../base-access-controller/check.md)
