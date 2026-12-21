---
title: ClassValidationAttributeInterface — атрибут проверки объекта
description: Интерфейс Bitrix\Main\Validation\Rule\ClassValidationAttributeInterface описывает PHP-атрибут класса, который проверяет объект целиком, например связь между свойствами.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `ClassValidationAttributeInterface` описывает PHP-атрибут, который ставят над классом. Атрибут проверяет объект целиком, когда правило зависит от нескольких свойств. Например, правило требует, чтобы было заполнено хотя бы одно из свойств `email` и `phone` или чтобы минимальная цена была не больше максимальной.

Сервис [ValidationService](../../validation-service/index.md) проверяет атрибуты класса методом [validate](../../validation-service/validate.md) после атрибутов свойств. Сервис вызывает метод [validateObject](validate-object.md) атрибута, даже если в свойствах уже нашлись ошибки.

Реализуйте интерфейс напрямую или наследуйте класс [AbstractClassValidationAttribute](../abstract-class-validation-attribute/index.md). Абстрактный класс добавляет свойство `$errorMessage` и защищенный метод `replaceWithCustomError` для своего текста ошибки. Чтобы атрибут действовал только в части групп проверки, реализуйте также интерфейс [ValidateByGroupInterface](../validate-by-group-interface/index.md).

Атрибут с интерфейсом [PropertyValidationAttributeInterface](../property-validation-attribute-interface/index.md) проверяет значение одного свойства или параметра.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateObject](validate-object.md) | Проверяет объект и возвращает результат с ошибками | |

## Атрибуты ядра {#implementations}

| Атрибут | Что проверяет |
| --- | --- |
| `Bitrix\Main\Validation\Rule\AtLeastOnePropertyNotEmpty` | Хотя бы одно свойство из списка не пустое |
| `Bitrix\Main\Validation\Rule\OnlyOneOfPropertyRequired` | Ровно одно свойство из списка не пустое |

Оба атрибута наследуют [AbstractClassValidationAttribute](../abstract-class-validation-attribute/index.md) и реализуют [ValidateByGroupInterface](../validate-by-group-interface/index.md).

## Какие атрибуты класса проверяет сервис {#service}

- Сервис читает атрибуты только у класса самого объекта. Атрибуты родительского класса остаются без проверки.
- Сервис не проверяет атрибут класса над свойством или параметром и не выдает ошибку.
- Код ошибки атрибута класса у проверяемого объекта равен коду, который задал атрибут. Если атрибут не задал код, код равен `0`. У вложенного объекта с атрибутом `Validatable` сервис добавляет в код путь к объекту. Подробнее — в разделе [Коды ошибок](../../validation-service/index.md#codes).

## Как написать свой атрибут {#extend}

1. Объявите класс с атрибутом PHP `#[Attribute(Attribute::TARGET_CLASS)]` и реализуйте интерфейс.
2. В методе [validateObject](validate-object.md) прочитайте свойства объекта и верните `ValidationResult`. Ошибки добавляйте объектами [ValidationError](../../validation-error/index.md).
3. Параметры проверки, например список свойств, примите в конструкторе.

## Примеры

**Пример.** Атрибут `DemoPriceRange` проверяет, что минимальная цена в фильтре не больше максимальной. Атрибуты `PositiveNumber` проверяют каждое свойство отдельно. Код проверяет фильтр с минимальной ценой `500` и максимальной `0`:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\ClassValidationAttributeInterface;
use Bitrix\Main\Validation\Rule\PositiveNumber;
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_CLASS)]
final class DemoPriceRange implements ClassValidationAttributeInterface
{
    public function validateObject(object $object): ValidationResult
    {
        $result = new ValidationResult();

        if ($object->minPrice > $object->maxPrice)
        {
            $result->addError(new ValidationError('Минимальная цена больше максимальной'));
        }

        return $result;
    }
}

#[DemoPriceRange]
final class DemoPriceFilter
{
    public function __construct(
        #[PositiveNumber]
        public readonly int $minPrice,
        #[PositiveNumber]
        public readonly int $maxPrice,
    )
    {
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$result = $validationService->validate(new DemoPriceFilter(500, 0));

foreach ($result->getErrors() as $error)
{
    echo $error->getCode() . ' — ' . $error->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
maxPrice — Значение поля должно быть не меньше, чем 1
0 — Минимальная цена больше максимальной
```

Сервис проверил атрибут класса, хотя свойство `maxPrice` не прошло проверку. Ошибка атрибута класса получила код `0`.

## Смотрите также

- [AbstractClassValidationAttribute](../abstract-class-validation-attribute/index.md)
- [PropertyValidationAttributeInterface](../property-validation-attribute-interface/index.md)
- [ValidationService](../../validation-service/index.md)
- [Валидация](../../../../../framework/validation.md)
