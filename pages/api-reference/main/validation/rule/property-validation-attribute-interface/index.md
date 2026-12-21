---
title: PropertyValidationAttributeInterface — атрибут проверки свойства или параметра
description: Интерфейс Bitrix\Main\Validation\Rule\PropertyValidationAttributeInterface описывает PHP-атрибут, который проверяет значение свойства объекта или параметра действия контроллера.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `PropertyValidationAttributeInterface` описывает PHP-атрибут, который проверяет одно значение. Атрибут ставят над свойством объекта или над параметром действия контроллера. Сервис [ValidationService](../../validation-service/index.md) находит такие атрибуты, создает их объекты и вызывает метод [validateProperty](validate-property.md) со значением.

Атрибут срабатывает в двух случаях:

- метод [validate](../../validation-service/validate.md) сервиса проверяет объект, например DTO с данными формы,
- контроллер подставляет аргументы в метод действия. Если значение не прошло проверку, контроллер не выполняет действие и добавляет ошибку с текстом `Invalid value to match parameter: [<параметр>] <текст ошибки>.`.

Реализуйте интерфейс напрямую, если пишете проверку в самом атрибуте. Если собираете проверку из готовых валидаторов, наследуйте класс [AbstractPropertyValidationAttribute](../abstract-property-validation-attribute/index.md). Чтобы атрибут действовал только в части групп проверки, реализуйте также интерфейс [ValidateByGroupInterface](../validate-by-group-interface/index.md).

Проверку всего объекта, например связи между свойствами, описывает интерфейс [ClassValidationAttributeInterface](../class-validation-attribute-interface/index.md).

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateProperty](validate-property.md) | Проверяет значение и возвращает результат с ошибками | |

## Атрибуты ядра {#implementations}

Атрибуты ядра лежат в пространстве имен `Bitrix\Main\Validation\Rule`. Все они реализуют и [ValidateByGroupInterface](../validate-by-group-interface/index.md) — принимают группы в параметре `groups`.

| Атрибуты | Как реализуют интерфейс |
| --- | --- |
| `NotEmpty`, `Length`, `Min`, `Max`, `Range`, `PositiveNumber`, `Email`, `Phone`, `InArray`, `Json`, `RegExp`, `Url` | Наследуют [AbstractPropertyValidationAttribute](../abstract-property-validation-attribute/index.md) и возвращают валидаторы из метода `getValidators` |
| `ElementsType`, `PhoneOrEmail` | Реализуют интерфейс напрямую |

Атрибут `Bitrix\Main\Validation\Rule\Recursive\Validatable` не реализует интерфейс. Сервис обрабатывает его отдельно и проверяет вложенный объект.

Параметры атрибутов — в разделе «Доступные атрибуты и валидаторы» статьи [Валидация](../../../../../framework/validation.md).

## Как написать свой атрибут {#extend}

1. Объявите класс с атрибутом PHP `#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]` и реализуйте интерфейс. Без `#[Attribute]` проверка завершится ошибкой PHP `Error` с текстом `Attempting to use non-attribute class`.
2. В методе [validateProperty](validate-property.md) проверьте значение и верните `ValidationResult`. Ошибки добавляйте объектами [ValidationError](../../validation-error/index.md).
3. Параметры проверки примите в конструкторе. PHP передает в конструктор аргументы из записи атрибута.

Если указать в `#[Attribute]` только `TARGET_PROPERTY`, атрибут над параметром действия вызовет ошибку PHP `Error` с текстом `Attribute "..." cannot target parameter`. Контроллер добавит ошибку и не выполнит действие. Сервис не проверяет атрибут свойства, который стоит над классом.

## Примеры

**Пример.** Атрибут `DemoUnitCode` проверяет код единицы измерения. Атрибут стоит над свойством DTO `DemoUnit` и над параметром действия контроллера `DemoUnitController`. Атрибут `Rule\Prefilters([])` убирает фильтры по умолчанию, чтобы пример работал из консоли. Код проверяет DTO через сервис и выполняет действие с тем же значением:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Validation\Rule\PropertyValidationAttributeInterface;
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]
final class DemoUnitCode implements PropertyValidationAttributeInterface
{
    public function validateProperty(mixed $propertyValue): ValidationResult
    {
        $result = new ValidationResult();

        if (!is_string($propertyValue) || !preg_match('/^[a-z]{1,5}$/', $propertyValue))
        {
            $result->addError(new ValidationError('Укажите код строчными латинскими буквами'));
        }

        return $result;
    }
}

final class DemoUnit
{
    public function __construct(
        #[DemoUnitCode]
        public readonly string $code,
    )
    {
    }
}

final class DemoUnitController extends Controller
{
    #[Rule\Prefilters([])]
    public function viewAction(#[DemoUnitCode] string $code)
    {
        return ['code' => $code];
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$error = $validationService->validate(new DemoUnit('KG'))->getErrors()[0];
echo $error->getCode() . ' — ' . $error->getMessage() . PHP_EOL;

$controller = new DemoUnitController();
var_dump($controller->run('view', [['code' => 'KG']]));
echo $controller->getErrors()[0]->getMessage();
```

Код выведет:

```text
code — Укажите код строчными латинскими буквами
NULL
Invalid value to match parameter: [code] Укажите код строчными латинскими буквами.
```

Сервис добавил в код ошибки имя свойства `code`. Контроллер не выполнил действие, потому что параметр `code` не прошел проверку.

## Смотрите также

- [AbstractPropertyValidationAttribute](../abstract-property-validation-attribute/index.md)
- [ClassValidationAttributeInterface](../class-validation-attribute-interface/index.md)
- [ValidateByGroupInterface](../validate-by-group-interface/index.md)
- [ValidationService](../../validation-service/index.md)
- [Валидация](../../../../../framework/validation.md)
