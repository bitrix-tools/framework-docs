---
title: AbstractPropertyValidationAttribute — основа атрибута проверки свойства
description: Абстрактный класс Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute — основа атрибута, который проверяет свойство или параметр списком валидаторов и заменяет их ошибки своим текстом.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AbstractPropertyValidationAttribute` — основа атрибута, который проверяет значение свойства или параметра готовыми валидаторами. Наследник перечисляет валидаторы [ValidatorInterface](../../validator/validator-interface/index.md) в методе `getValidators`. Метод [validateProperty](validate-property.md) вызывает их по очереди и собирает ошибки.

Класс реализует интерфейс [PropertyValidationAttributeInterface](../property-validation-attribute-interface/index.md). Наследуйте его, если проверку можно собрать из валидаторов ядра или своих валидаторов. Если пишете проверку в самом атрибуте, реализуйте интерфейс напрямую.

Класс задает свойство `$errorMessage`. Если в нем есть текст, атрибут заменяет все ошибки валидаторов одной ошибкой с этим текстом.

Класс абстрактный — создать его объект нельзя.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateProperty](validate-property.md) | Проверяет значение валидаторами атрибута | |

## Атрибуты ядра {#implementations}

Атрибуты `NotEmpty`, `Length`, `Min`, `Max`, `Range`, `PositiveNumber`, `Email`, `Phone`, `InArray`, `Json`, `RegExp` и `Url` из пространства имен `Bitrix\Main\Validation\Rule` наследуют этот класс. Все они принимают текст ошибки в параметре `errorMessage` и реализуют [ValidateByGroupInterface](../validate-by-group-interface/index.md). Какие валидаторы подключает каждый атрибут — в разделе [Валидаторы ядра](../../validator/validator-interface/index.md#implementations).

## Что реализует наследник {#extend}

Наследник обязан реализовать один метод:

| Метод | Что делает |
| --- | --- |
| `abstract protected getValidators(): array` | Возвращает массив валидаторов `ValidatorInterface`. Метод [validateProperty](validate-property.md) вызывает их в порядке массива |

Класс берет из трейта `Bitrix\Main\Validation\Rule\ValidationErrorTrait` свойство и защищенные методы. Наследник может использовать их в своем коде:

| Свойство или метод | Что делает |
| --- | --- |
| `$errorMessage` | Хранит текст ошибки атрибута — строку, объект `LocalizableMessageInterface` или `null`. По умолчанию — `null` |
| `getError(): ?ValidationError` | Возвращает ошибку с текстом из `$errorMessage` или `null`, если текста нет |
| `replaceWithCustomError(ValidationResult $result, ?ValidatorInterface $validator = null): ValidationResult` | Заменяет ошибки результата одной ошибкой с текстом из `$errorMessage`. Если результат без ошибок или текста нет, возвращает результат без изменений |
| `getFailedValidator(ValidationResult $result): ?ValidatorInterface` | Возвращает валидатор из первой ошибки результата |

Чтобы атрибут принимал текст ошибки, объявите в конструкторе параметр `protected string|LocalizableMessageInterface|null $errorMessage = null`. Готовые атрибуты ядра делают так же.

Класс не реализует [ValidateByGroupInterface](../validate-by-group-interface/index.md). Чтобы атрибут действовал только в части групп проверки, реализуйте интерфейс в наследнике и примите группы в конструкторе.

Объявите класс-наследник с атрибутом PHP `#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]`, как в разделе [Как написать свой атрибут](../property-validation-attribute-interface/index.md#extend) страницы интерфейса.

## Наследование {#inheritance}

Класс реализует интерфейс [PropertyValidationAttributeInterface](../property-validation-attribute-interface/index.md). Как класс реализует метод [validateProperty](validate-property.md) — на странице метода.

## Примеры

**Пример.** Атрибут `DemoUnitCode` проверяет код единицы измерения двумя валидаторами ядра — длину строки и латинские строчные буквы. Над свойством `shortCode` атрибут получает свою максимальную длину и текст ошибки. Код проверяет DTO через сервис:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Localization\LocalizableMessageInterface;
use Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute;
use Bitrix\Main\Validation\Validator\LengthValidator;
use Bitrix\Main\Validation\Validator\RegExpValidator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]
final class DemoUnitCode extends AbstractPropertyValidationAttribute
{
    public function __construct(
        private readonly int $maxLength = 5,
        protected string|LocalizableMessageInterface|null $errorMessage = null,
    )
    {
    }

    protected function getValidators(): array
    {
        return [
            new LengthValidator(min: 1, max: $this->maxLength),
            new RegExpValidator('/^[a-z]+$/'),
        ];
    }
}

final class DemoUnit
{
    public function __construct(
        #[DemoUnitCode]
        public readonly string $code,
        #[DemoUnitCode(maxLength: 3, errorMessage: 'Укажите короткий код единицы')]
        public readonly string $shortCode,
    )
    {
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$result = $validationService->validate(new DemoUnit('Kilogram', 'Kilo'));

foreach ($result->getErrors() as $error)
{
    echo $error->getCode() . ' — ' . $error->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
code — Длина строки должна быть не больше, чем 5 знаков
code — Значения поля не соответствует регулярному выражению
shortCode — Укажите короткий код единицы
```

Для свойства `code` атрибут вернул ошибки обоих валидаторов. Для свойства `shortCode` атрибут заменил их одной ошибкой со своим текстом.

## Смотрите также

- [PropertyValidationAttributeInterface](../property-validation-attribute-interface/index.md)
- [ValidatorInterface](../../validator/validator-interface/index.md)
- [ValidationService](../../validation-service/index.md)
- [Валидация](../../../../../framework/validation.md)
