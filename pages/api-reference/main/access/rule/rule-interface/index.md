---
title: RuleInterface — контракт правила доступа
description: Интерфейс Bitrix\Main\Access\Rule\RuleInterface задает конструктор правила и метод execute, который решает, разрешено ли пользователю действие с объектом.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `RuleInterface` описывает правило доступа: объект, который решает, разрешено ли пользователю действие с объектом или без него. Правило создает фабрика [RuleFactory](../rule-factory/index.md) по строке действия, а вызывает его контроллер доступа — обычно наследник [BaseAccessController](../../base-access-controller/index.md).

Готовая основа правила — абстрактный класс [AbstractRule](../abstract-rule/index.md). Он реализует интерфейс и сохраняет контроллер и модель пользователя в свойствах. Интерфейс реализуют напрямую, если правило не хочет зависеть от базового класса. Прикладной код правило не вызывает: он проверяет право методами контроллера.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает правило для контроллера доступа | |
| [execute](execute.md) | Решает, разрешено ли пользователю действие | |

## Реализации

| Класс | Описание |
| --- | --- |
| [AbstractRule](../abstract-rule/index.md) | Абстрактная основа правила: принимает контроллер, сохраняет модель пользователя и оставляет реализацию `execute` наследнику |
| `Bitrix\Catalog\Access\Rule\BaseRule` | Основа правил модуля `catalog`, наследник `AbstractRule` |

## Примеры

**Пример.** Код объявляет правило, которое реализует интерфейс напрямую, без `AbstractRule`. Правило разрешает действие, только если в параметрах пришло значение `allow`:

```php
<?php
namespace
{
    require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';
}

namespace Demo\Access
{
    use Bitrix\Main\Access\AccessibleController;
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\Rule\RuleInterface;

    final class ParametrizedRule implements RuleInterface
    {
        private AccessibleController $controller;

        public function __construct(AccessibleController $controller)
        {
            $this->controller = $controller;
        }

        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return is_array($params) && ($params['allow'] ?? false) === true;
        }
    }
}

namespace
{
    use Demo\Access\ParametrizedRule;
    use Bitrix\Main\UserField\Access\UserFieldAccessController;

    $rule = new ParametrizedRule(new UserFieldAccessController(1));

    var_export($rule->execute(null, ['allow' => true]));
    echo PHP_EOL;
    var_export($rule->execute(null, []));
}
```

Код выведет:

```text
true
false
```

## Смотрите также

- [AbstractRule](../abstract-rule/index.md)
- [RuleFactory](../rule-factory/index.md)
- [AccessibleController](../../accessible-controller/index.md)
- [AccessibleItem](../../accessible-item/index.md)
