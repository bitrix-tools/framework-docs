---
title: Создать правило по действию RuleControllerFactory::createFromAction
description: Метод RuleControllerFactory::createFromAction находит класс правила по строке действия и пространству имен контроллера и создает его объект. Если класса нет или он не реализует RuleInterface, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RuleControllerFactory::createFromAction` создает объект правила для действия. Метод [BaseAccessController::check](../../../base-access-controller/check.md) вызывает его в начале проверки права, а затем вызывает у правила метод [execute](../../abstract-rule/execute.md).

Сигнатура метода в классе `Bitrix\Main\Access\Rule\Factory\RuleControllerFactory`:

```php
public function createFromAction(string $action, AccessibleController $controller): ?RuleInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает действие, например `user_field_view` |
| controller\* | `Bitrix\Main\Access\AccessibleController` | Задает контроллер доступа. Фабрика берет пространство имен его класса и передает сам контроллер в конструктор правила |

## Возвращаемое значение

Метод возвращает объект класса правила, который реализует интерфейс [RuleInterface](../../rule-interface/index.md). Если класса нет или он не реализует [RuleInterface](../../rule-interface/index.md), метод возвращает `null`. Метод `BaseAccessController::check` в этом случае выбрасывает исключение `Bitrix\Main\Access\Exception\UnknownActionException`.

## Особенности

- Имя класса строит защищенный метод `getClassName`. Как фабрика по умолчанию строит имя, описано в разделе [Когда использовать](index.md) на странице класса.
- Пространство имен берется у класса объекта контроллера. Если унаследовать контроллер в другом пространстве имен, фабрика будет искать правила там.
- Метод проверяет класс функцией `class_exists`, поэтому срабатывает автозагрузка.
- Если класс правила абстрактный, метод выбрасывает `ReflectionException`.
- Метод создает новый объект правила при каждом вызове и передает контроллер в конструктор правила.
- Наследники из модулей меняют поиск класса — см. раздел [Наследники](index.md#inheritors).

## Примеры

**Пример.** Код получает правило для действия `user_field_view` контроллера пользовательских полей, затем запрашивает правило для действия `user_field_edit`, для которого класса правила нет:

```php
<?php
use Bitrix\Main\Access\Rule\Factory\RuleControllerFactory;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$controller = UserFieldAccessController::getInstance(1);
$factory = new RuleControllerFactory();

$rule = $factory->createFromAction('user_field_view', $controller);
echo get_class($rule) . "\n";

var_export($factory->createFromAction('user_field_edit', $controller));
```

Код выведет:

```text
Bitrix\Main\UserField\Access\Rule\UserFieldViewRule
NULL
```

## Смотрите также

- [RuleControllerFactory](index.md)
- [BaseAccessController::check](../../../base-access-controller/check.md)
- [AbstractRule::execute](../../abstract-rule/execute.md)
