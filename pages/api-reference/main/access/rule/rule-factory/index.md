---
title: RuleFactory — фабрика правил доступа
description: Интерфейс Bitrix\Main\Access\Rule\RuleFactory объявляет метод, который создает правило доступа для действия по объекту контроллера прав.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `RuleFactory` задает контракт фабрики правил доступа. По строке действия и объекту контроллера прав фабрика возвращает правило, которое проверяет, разрешено ли пользователю действие. Контроллер [BaseAccessController](../../base-access-controller/index.md) создает фабрику по умолчанию в конструкторе и хранит ее в защищенном свойстве `$ruleFactory`, а метод [check](../../base-access-controller/check.md) получает у фабрики правило для действия.

Свою реализацию пишут, когда контроллеру нужен другой способ выбрать класс правила. Наследник `BaseAccessController` присваивает ее свойству `$ruleFactory` в конструкторе после вызова `parent::__construct($userId)`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromAction](create-from-action.md) | Создает правило доступа для действия или возвращает `null` | |

## Реализации

Интерфейс реализуют фабрики, которые выбирают класс правила по-своему.

| Класс | Описание |
| --- | --- |
| `Bitrix\Main\Access\Rule\Factory\RuleControllerFactory` | Фабрика по умолчанию. Строит имя класса из строки действия и ищет класс в пространстве имен `<пространство имен контроллера>\Rule`. Контроллер создает ее в конструкторе |
| `Bitrix\Catalog\Access\Rule\Factory\CatalogRuleFactory` | Реализация модуля `catalog`. Берет имя правила из карты действий, а если правила для действия нет, подставляет базовое правило |

## Как реализовать фабрику

Реализация интерфейса объявляет метод `createFromAction` и возвращает объект, класс которого реализует интерфейс [RuleInterface](../rule-interface/index.md), либо `null`, если правила для действия нет. Контракт [RuleInterface](../rule-interface/index.md) требует передать объект контроллера в конструктор правила, поэтому фабрика создает правило с этим аргументом.

Свойство `$ruleFactory` типизировано интерфейсом `RuleFactory`, поэтому присвоить ему можно только объект класса, который реализует этот интерфейс. Класс с методом `createFromAction`, но без `implements RuleFactory`, вызовет `TypeError`.

**Пример.** Код объявляет фабрику, которая отдает правило только для действия `document_read`, и контроллер, который использует эту фабрику. Код проверяет два действия: для `document_read` контроллер возвращает результат правила, для `document_edit` фабрика не находит правило и контроллер сообщает об ошибке.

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
        public function __construct(int $userId)
        {
            parent::__construct($userId);
            $this->ruleFactory = new DocumentRuleFactory();
        }

        protected function loadItem(?int $itemId = null): ?AccessibleItem
        {
            return null;
        }

        protected function loadUser(int $userId): AccessibleUser
        {
            return new DemoUserModel($userId);
        }
    }

    final class DocumentRuleFactory implements \Bitrix\Main\Access\Rule\RuleFactory
    {
        public function createFromAction(string $action, \Bitrix\Main\Access\AccessibleController $controller): ?\Bitrix\Main\Access\Rule\RuleInterface
        {
            if ($action !== 'document_read')
            {
                return null;
            }

            return new \Demo\Access\Rule\DocumentReadRule($controller);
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
    use Bitrix\Main\Access\Exception\UnknownActionException;
    use Demo\Access\DocumentAccessController;

    $controller = new DocumentAccessController(1);

    var_export($controller->check('document_read'));
    echo PHP_EOL;

    try
    {
        $controller->check('document_edit');
    }
    catch (UnknownActionException $e)
    {
        echo get_class($e), PHP_EOL;
    }
}
```

Код выведет:

```text
true
Bitrix\Main\Access\Exception\UnknownActionException
```

## Смотрите также

- [RuleInterface](../rule-interface/index.md)
- [AbstractRule](../abstract-rule/index.md)
- [BaseAccessController::check](../../base-access-controller/check.md)
- [RuleControllerFactory](../factory/rule-controller-factory/index.md)
