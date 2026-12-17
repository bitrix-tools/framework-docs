---
title: Создать правило для контроллера RuleInterface::__construct
description: Интерфейс RuleInterface объявляет конструктор с одним параметром — объектом контроллера доступа. Фабрика правил создает реализацию и передает в конструктор этот объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Интерфейс `RuleInterface` объявляет конструктор, поэтому все реализации создаются одинаково — с объектом контроллера доступа. На эту сигнатуру опирается [фабрика правил](../rule-factory/index.md). Реализация по умолчанию создает объект класса правила рефлексией и передает в конструктор контроллер, для которого строит правило.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Rule\RuleInterface`:

```php
public function __construct(AccessibleController $controller);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controller\* | `Bitrix\Main\Access\AccessibleController` | Задает объект контроллера доступа, который создает правило. Через контроллер реализация получает модель пользователя и может проверить другие действия |

## Особенности

- Фабрика правил по умолчанию создает объект через рефлексию классом `ReflectionClass` и передает один аргумент — контроллер. Другие аргументы фабрика не передает.
- Наследник [AbstractRule](../abstract-rule/index.md) вызывает конструктор базового класса и сохраняет контроллер в свойстве `$controller`, а модель пользователя — в свойстве `$user`. Модель класс получает методом контроллера [getUser](../../accessible-controller/get-user.md).
- Если реализация объявляет свой конструктор, вызовите в нем `parent::__construct($controller)`. Без этого вызова конструктор базового класса не выполнится, а свойства `$controller` и `$user` заполняются только в нем. Обращение к `$this->user` в методе `execute` завершится ошибкой.

## Примеры

**Пример.** Код объявляет правило наследником [AbstractRule](../abstract-rule/index.md) со своим конструктором и создает его с контроллером пользовательских полей модуля `main`. Метод `execute` берет идентификатор пользователя из сохраненной модели:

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
    use Bitrix\Main\Access\Rule\AbstractRule;

    final class DemoRule extends AbstractRule
    {
        public function __construct(AccessibleController $controller)
        {
            parent::__construct($controller);
        }

        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            echo $this->user->getUserId(), PHP_EOL;

            return true;
        }
    }
}

namespace
{
    use Bitrix\Main\UserField\Access\UserFieldAccessController;
    use Demo\Access\DemoRule;

    $controller = new UserFieldAccessController(1);
    $rule = new DemoRule($controller);

    var_export($rule->execute());
}
```

Код выведет:

```text
1
true
```

## Смотрите также

- [RuleInterface::execute](execute.md)
- [RuleFactory](../rule-factory/index.md)
- [AbstractRule](../abstract-rule/index.md)
- [RuleControllerFactory: createFromAction](../factory/rule-controller-factory/create-from-action.md)
