---
title: Проверить значение валидаторами атрибута AbstractPropertyValidationAttribute::validateProperty
description: Метод AbstractPropertyValidationAttribute::validateProperty вызывает все валидаторы атрибута, собирает их ошибки и при заданном тексте заменяет их одной ошибкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractPropertyValidationAttribute::validateProperty` проверяет значение валидаторами, которые возвращает метод наследника `getValidators`. Метод реализует метод интерфейса [PropertyValidationAttributeInterface](../property-validation-attribute-interface/validate-property.md).

Сигнатура метода в классе `Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute`:

```php
public function validateProperty(mixed $propertyValue): ValidationResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| propertyValue\* | `mixed` | Задает значение, которое нужно проверить. Метод передает его каждому валидатору без изменений |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\ValidationResult` — наследник [Result](../../../result/index.md). Состав ошибок зависит от свойства `$errorMessage` атрибута.

| Значение `$errorMessage` | Ошибки в результате |
| --- | --- |
| `null` | Ошибки всех валидаторов в порядке массива из `getValidators` |
| Строка или объект `LocalizableMessageInterface` | Одна ошибка [ValidationError](../../validation-error/index.md) с этим текстом и кодом `0`. Метод [getFailedValidator](../../validation-error/get-failed-validator.md) ошибки возвращает первый валидатор, который нашел ошибку |

Если ни один валидатор не нашел ошибок, результат пустой при любом значении `$errorMessage`.

## Особенности

- Метод вызывает все валидаторы, даже если первый уже нашел ошибку.
- Метод берет валидатор для замененной ошибки из первой ошибки каждого валидатора по очереди. Если валидатор не передал себя в ошибку через `failedValidator`, метод берет валидатор из ошибки следующего.
- Пустая строка в `$errorMessage` тоже заменяет ошибки. В результате остается одна ошибка с пустым текстом.
- Метод не перехватывает исключения валидаторов. Например, конструктор `LengthValidator` без границ `min` и `max` выбрасывает `Bitrix\Main\ArgumentException` уже в методе `getValidators`.

## Примеры

**Пример.** Атрибут `DemoUnitName` проверяет название единицы измерения двумя валидаторами. Код проверяет пустую строку атрибутом без текста ошибки и с текстом:

```php
<?php
use Bitrix\Main\Localization\LocalizableMessageInterface;
use Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute;
use Bitrix\Main\Validation\Validator\LengthValidator;
use Bitrix\Main\Validation\Validator\NotEmptyValidator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]
final class DemoUnitName extends AbstractPropertyValidationAttribute
{
    public function __construct(
        protected string|LocalizableMessageInterface|null $errorMessage = null,
    )
    {
    }

    protected function getValidators(): array
    {
        return [
            new NotEmptyValidator(),
            new LengthValidator(min: 2),
        ];
    }
}

$attributes = [
    new DemoUnitName(),
    new DemoUnitName('Укажите название единицы'),
];

foreach ($attributes as $attribute)
{
    foreach ($attribute->validateProperty('')->getErrors() as $error)
    {
        $class = (new ReflectionClass($error->getFailedValidator()))->getShortName();
        echo $class . ' — ' . $error->getMessage() . PHP_EOL;
    }
}
```

Код выведет:

```text
NotEmptyValidator — Значение поля не может быть пустым
LengthValidator — Длина строки должна быть не меньше, чем 2 знака
NotEmptyValidator — Укажите название единицы
```

Без текста атрибут вернул ошибки обоих валидаторов. С текстом атрибут вернул одну ошибку и сохранил в ней первый валидатор, который нашел ошибку, — `NotEmptyValidator`.

## Смотрите также

- [PropertyValidationAttributeInterface::validateProperty](../property-validation-attribute-interface/validate-property.md)
- [ValidatorInterface::validate](../../validator/validator-interface/validate.md)
- [ValidationError::getFailedValidator](../../validation-error/get-failed-validator.md)
