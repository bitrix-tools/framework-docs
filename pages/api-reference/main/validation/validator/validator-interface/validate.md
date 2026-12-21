---
title: Проверить значение ValidatorInterface::validate
description: Метод ValidatorInterface::validate проверяет одно значение и возвращает ValidationResult. Если значение не прошло проверку, результат содержит ошибки ValidationError.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidatorInterface::validate` проверяет одно значение. Если значение не прошло проверку, метод добавляет в результат ошибку.

Сигнатура метода в интерфейсе `Bitrix\Main\Validation\Validator\ValidatorInterface`:

```php
public function validate(mixed $value): ValidationResult;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает значение, которое нужно проверить. Значение может быть любого типа. Валидатор сам проверяет тип |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\ValidationResult`. Класс наследует [Result](../../../result/index.md) и не добавляет своих методов. Если значение прошло проверку, метод `isSuccess` результата возвращает `true`, а метод [getErrors](../../../result/get-errors.md) — пустой массив.

## Как реализовать метод {#extend}

- Создайте новый объект `ValidationResult` при каждом вызове и верните его.
- Ошибку добавляйте объектом [ValidationError](../../validation-error/index.md). Передайте валидатор в аргументе `failedValidator: $this`. Тогда метод [getFailedValidator](../../validation-error/get-failed-validator.md) ошибки вернет ваш валидатор.
- Если значение неподходящего типа, добавьте ошибку, а не выбрасывайте исключение. Так поступают валидаторы ядра, например `LengthValidator` для значения, которое не строка.
- Код ошибки можно не задавать. Сервис [ValidationService](../../validation-service/index.md) добавит в код путь к свойству. Если валидатор задал свой код, сервис допишет путь перед ним через точку.
- Если атрибут-наследник [AbstractPropertyValidationAttribute](../../rule/abstract-property-validation-attribute/index.md) получил текст в параметре `errorMessage`, он заменит ошибки валидатора одной ошибкой с этим текстом.

## Примеры

**Пример.** Валидатор `DemoPackStepValidator` проверяет, что количество товара кратно числу штук в упаковке. Код проверяет значения `12` и `10` при упаковке по шесть штук:

```php
<?php
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;
use Bitrix\Main\Validation\Validator\ValidatorInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPackStepValidator implements ValidatorInterface
{
    public function __construct(
        private readonly int $step,
    )
    {
    }

    public function validate(mixed $value): ValidationResult
    {
        $result = new ValidationResult();

        if (!is_int($value) || $value % $this->step !== 0)
        {
            $result->addError(new ValidationError(
                'Количество должно быть кратно ' . $this->step,
                failedValidator: $this
            ));
        }

        return $result;
    }
}

$validator = new DemoPackStepValidator(6);

var_dump($validator->validate(12)->isSuccess());

$result = $validator->validate(10);
var_dump($result->isSuccess());
echo $result->getErrors()[0]->getMessage() . PHP_EOL;
var_dump($result->getErrors()[0]->getFailedValidator() === $validator);
```

Код выведет:

```text
bool(true)
bool(false)
Количество должно быть кратно 6
bool(true)
```

Метод `getFailedValidator` ошибки вернул тот же объект валидатора, который нашел ошибку.

## Смотрите также

- [ValidationError](../../validation-error/index.md)
- [ValidationError::getFailedValidator](../../validation-error/get-failed-validator.md)
- [AbstractPropertyValidationAttribute::validateProperty](../../rule/abstract-property-validation-attribute/validate-property.md)
