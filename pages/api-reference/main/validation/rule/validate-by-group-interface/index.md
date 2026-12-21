---
title: ValidateByGroupInterface — атрибут проверки с группами
description: Интерфейс Bitrix\Main\Validation\Rule\ValidateByGroupInterface описывает атрибут проверки, который действует только в перечисленных группах проверки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `ValidateByGroupInterface` описывает атрибут проверки с группами. Группа позволяет проверять один объект по разным правилам, например при создании и при изменении записи. Атрибут возвращает свои группы методом [getGroups](get-groups.md), а сервис [ValidationService](../../validation-service/index.md) применяет атрибут, только если группа проверки есть в этом списке.

Сервис читает группы, только если атрибут реализует интерфейс. Атрибут без интерфейса действует во всех группах, даже если в его конструкторе есть параметр `groups`.

Реализуйте интерфейс вместе с [PropertyValidationAttributeInterface](../property-validation-attribute-interface/index.md) или [ClassValidationAttributeInterface](../class-validation-attribute-interface/index.md). Абстрактные классы [AbstractPropertyValidationAttribute](../abstract-property-validation-attribute/index.md) и [AbstractClassValidationAttribute](../abstract-class-validation-attribute/index.md) не реализуют этот интерфейс. Наследник добавляет его сам.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getGroups](get-groups.md) | Возвращает группы, в которых действует атрибут | |

## Атрибуты ядра {#implementations}

Все атрибуты ядра с параметром `groups` реализуют интерфейс:

- атрибуты свойств `NotEmpty`, `Length`, `Min`, `Max`, `Range`, `PositiveNumber`, `Email`, `Phone`, `PhoneOrEmail`, `InArray`, `Json`, `RegExp`, `Url` и `ElementsType`,
- атрибуты класса `AtLeastOnePropertyNotEmpty` и `OnlyOneOfPropertyRequired`.

Атрибут `Validatable` не реализует интерфейс. Сервис проверяет вложенный объект при любой группе и передает ему ту же группу.

## Как сервис выбирает атрибуты по группе {#groups}

Сервис применяет атрибут, если выполнено одно из условий:

- код вызвал метод [validate](../../validation-service/validate.md) без группы,
- атрибут не реализует интерфейс,
- метод [getGroups](get-groups.md) вернул пустой массив,
- хотя бы одна группа атрибута совпала с группой проверки.

Как сервис сравнивает группы — в разделе [Как сервис выбирает атрибуты по группе](../../group/validation-group/index.md#attributes) страницы `ValidationGroup`. Метод [validateParameter](../../validation-service/validate-parameter.md) и проверка параметров действий контроллера работают без группы и применяют все атрибуты.

## Примеры

**Пример.** Атрибут `DemoExistingId` проверяет идентификатор единицы измерения только в группах `update` и `delete`. Код проверяет один объект без группы и с тремя группами:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\PropertyValidationAttributeInterface;
use Bitrix\Main\Validation\Rule\ValidateByGroupInterface;
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]
final class DemoExistingId implements PropertyValidationAttributeInterface, ValidateByGroupInterface
{
    public function __construct(
        private readonly array $groups = [],
    )
    {
    }

    public function getGroups(): array
    {
        return $this->groups;
    }

    public function validateProperty(mixed $propertyValue): ValidationResult
    {
        $result = new ValidationResult();

        if (!is_int($propertyValue) || $propertyValue <= 0)
        {
            $result->addError(new ValidationError('Укажите идентификатор единицы'));
        }

        return $result;
    }
}

final class DemoUnit
{
    public function __construct(
        #[DemoExistingId(groups: ['update', 'delete'])]
        public readonly int $id,
    )
    {
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$unit = new DemoUnit(0);

foreach ([null, 'create', 'update', 'delete'] as $group)
{
    $isSuccess = $validationService->validate($unit, $group)->isSuccess();
    echo ($group ?? 'null') . ': ' . ($isSuccess ? 'ok' : 'error') . PHP_EOL;
}
```

Код выведет:

```text
null: error
create: ok
update: error
delete: error
```

Без группы сервис применил атрибут. В группе `create` атрибут не действует, поэтому объект прошел проверку.

## Смотрите также

- [ValidationGroup](../../group/validation-group/index.md)
- [ValidationService::validate](../../validation-service/validate.md)
- [Группы валидации](../../../../../framework/validation.md#groups)
