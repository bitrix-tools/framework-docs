---
title: AbstractClassValidationAttribute — основа атрибута проверки объекта
description: Абстрактный класс Bitrix\Main\Validation\Rule\AbstractClassValidationAttribute — основа атрибута класса со своим текстом ошибки. Наследник реализует метод validateObject.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AbstractClassValidationAttribute` — основа атрибута, который проверяет объект целиком. Класс объявляет, что реализует интерфейс [ClassValidationAttributeInterface](../class-validation-attribute-interface/index.md), но метод [validateObject](../class-validation-attribute-interface/validate-object.md) не реализует. Наследник пишет проверку в этом методе сам.

Класс добавляет наследнику свойство `$errorMessage` и защищенный метод `replaceWithCustomError`. С ними атрибут может заменить свои ошибки текстом, который передали в записи атрибута.

В отличие от [AbstractPropertyValidationAttribute](../abstract-property-validation-attribute/index.md), класс не вызывает валидаторы и сам не заменяет ошибки. Если наследник не вызовет `replaceWithCustomError`, текст из `$errorMessage` в результат не попадет.

Класс абстрактный — создать его объект нельзя. Своих публичных методов класс не объявляет.

## Атрибуты ядра {#implementations}

Атрибуты `Bitrix\Main\Validation\Rule\AtLeastOnePropertyNotEmpty` и `Bitrix\Main\Validation\Rule\OnlyOneOfPropertyRequired` наследуют этот класс. Оба атрибута принимают текст ошибки в параметре `errorMessage` и реализуют [ValidateByGroupInterface](../validate-by-group-interface/index.md).

## Что реализует наследник {#extend}

Наследник обязан реализовать метод интерфейса:

| Метод | Что делает |
| --- | --- |
| `validateObject(object $object): ValidationResult` | Проверяет объект и возвращает результат. Подробнее — на странице [validateObject](../class-validation-attribute-interface/validate-object.md) |

Класс берет из трейта `Bitrix\Main\Validation\Rule\ValidationErrorTrait` свойство и защищенные методы:

| Свойство или метод | Что делает |
| --- | --- |
| `$errorMessage` | Хранит текст ошибки атрибута — строку, объект `LocalizableMessageInterface` или `null`. По умолчанию — `null` |
| `getError(): ?ValidationError` | Возвращает ошибку с текстом из `$errorMessage` или `null`, если текста нет |
| `replaceWithCustomError(ValidationResult $result, ?ValidatorInterface $validator = null): ValidationResult` | Заменяет ошибки результата одной ошибкой с текстом из `$errorMessage`. Если результат без ошибок или текста нет, возвращает результат без изменений. Метод передает в новую ошибку валидатор из второго аргумента |
| `getFailedValidator(ValidationResult $result): ?ValidatorInterface` | Возвращает валидатор из первой ошибки результата |

Порядок действий:

1. Объявите класс-наследник с атрибутом PHP `#[Attribute(Attribute::TARGET_CLASS)]`.
2. Чтобы атрибут принимал текст ошибки, объявите в конструкторе параметр `protected string|LocalizableMessageInterface|null $errorMessage = null`.
3. В методе `validateObject` соберите ошибки в `ValidationResult` и верните результат метода `replaceWithCustomError`.
4. Чтобы атрибут действовал только в части групп проверки, реализуйте [ValidateByGroupInterface](../validate-by-group-interface/index.md). Абстрактный класс не реализует этот интерфейс.

## Наследование {#inheritance}

Класс реализует интерфейс [ClassValidationAttributeInterface](../class-validation-attribute-interface/index.md). Наследник реализует метод интерфейса [validateObject](../class-validation-attribute-interface/validate-object.md).

## Примеры

**Пример.** Атрибут `DemoPriceRange` проверяет, что минимальная цена не больше максимальной. Класс `DemoCatalogPriceFilter` передает в атрибут свой текст ошибки. Код проверяет оба фильтра с неверным диапазоном и фильтр с верным:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Localization\LocalizableMessageInterface;
use Bitrix\Main\Validation\Rule\AbstractClassValidationAttribute;
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_CLASS)]
final class DemoPriceRange extends AbstractClassValidationAttribute
{
    public function __construct(
        protected string|LocalizableMessageInterface|null $errorMessage = null,
    )
    {
    }

    public function validateObject(object $object): ValidationResult
    {
        $result = new ValidationResult();

        if ($object->minPrice > $object->maxPrice)
        {
            $result->addError(new ValidationError('Минимальная цена больше максимальной'));
        }

        return $this->replaceWithCustomError($result);
    }
}

#[DemoPriceRange]
final class DemoPriceFilter
{
    public function __construct(
        public readonly int $minPrice,
        public readonly int $maxPrice,
    )
    {
    }
}

#[DemoPriceRange(errorMessage: 'Проверьте диапазон цен')]
final class DemoCatalogPriceFilter
{
    public function __construct(
        public readonly int $minPrice,
        public readonly int $maxPrice,
    )
    {
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');

echo $validationService->validate(new DemoPriceFilter(500, 100))->getErrors()[0]->getMessage() . PHP_EOL;
echo $validationService->validate(new DemoCatalogPriceFilter(500, 100))->getErrors()[0]->getMessage() . PHP_EOL;
var_dump($validationService->validate(new DemoCatalogPriceFilter(100, 500))->isSuccess());
```

Код выведет:

```text
Минимальная цена больше максимальной
Проверьте диапазон цен
bool(true)
```

## Смотрите также

- [ClassValidationAttributeInterface](../class-validation-attribute-interface/index.md)
- [AbstractPropertyValidationAttribute](../abstract-property-validation-attribute/index.md)
- [ValidationService](../../validation-service/index.md)
- [Валидация](../../../../../framework/validation.md)
