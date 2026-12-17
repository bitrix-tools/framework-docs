---
title: Проверить действие RuleInterface::execute
description: Метод RuleInterface::execute решает, разрешено ли пользователю действие с объектом или без него. Контроллер доступа вызывает его в методе check и возвращает результат как ответ на проверку права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RuleInterface::execute` решает, разрешено ли пользователю действие. Правило получает объект, с которым выполняется действие, и дополнительные параметры проверки. Результат возвращается как ответ на проверку права: `true` — действие разрешено, `false` — запрещено.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Rule\RuleInterface`:

```php
public function execute(?AccessibleItem $item = null, $params = null): bool;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| item | `Bitrix\Main\Access\AccessibleItem` или `null` | Задает объект, с которым выполняется действие. Для действия без объекта, например создания, передается `null`. Значение по умолчанию — `null` |
| params | не типизирован | Задает дополнительные данные проверки. Значение по умолчанию — `null`. Состав параметров задает вызывающий код: контроллер передает их из метода проверки |

## Возвращаемое значение

Метод возвращает `bool`: `true`, если действие разрешено, и `false`, если запрещено. Тип объявлен в сигнатуре, поэтому реализация обязана вернуть логическое значение.

## Особенности

- Правило вызывает контроллер доступа в методе [check](../../base-access-controller/check.md) и передает ему те же объект и параметры, которые получил сам.
- Перед правилом контроллер отправляет событие `OnBeforeCheckAccess`: если обработчик события уже вернул ответ, правило не вызывается.
- После правила контроллер отправляет событие `OnAfterCheckAccess` и может заменить результат правила своим ответом.
- Правило не проверяет права само по себе, если не получило для этого данных. Например, правило модуля берет права пользователя из модели, которую сохранил конструктор.
- Метод `batchCheck` контроллера вызывает `check` для каждого действия запроса, поэтому правило одного действия не влияет на результаты других действий пакета.

## Примеры

**Пример.** Код объявляет правило, которое реализует интерфейс напрямую и разрешает действие только при параметре `allow` со значением `true`. Код вызывает правило с разными параметрами:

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

    final class AllowParamRule implements RuleInterface
    {
        public function __construct(AccessibleController $controller)
        {
        }

        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return is_array($params) && ($params['allow'] ?? false) === true;
        }
    }
}

namespace
{
    use Bitrix\Main\UserField\Access\UserFieldAccessController;
    use Demo\Access\AllowParamRule;

    $rule = new AllowParamRule(new UserFieldAccessController(1));

    var_export($rule->execute(null, ['allow' => true]));
    echo PHP_EOL;
    var_export($rule->execute(null, ['allow' => false]));
    echo PHP_EOL;
    var_export($rule->execute());
}
```

Код выведет:

```text
true
false
false
```

## Смотрите также

- [RuleInterface::__construct](construct.md)
- [AbstractRule](../abstract-rule/index.md)
- [BaseAccessController::check](../../base-access-controller/check.md)
- [BaseAccessController::batchCheck](../../base-access-controller/batch-check.md)
