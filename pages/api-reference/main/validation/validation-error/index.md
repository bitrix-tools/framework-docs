---
title: ValidationError — ошибка валидации
description: Класс Bitrix\Main\Validation\ValidationError — ошибка проверки данных в результате ValidationService. Хранит сообщение, код с путем к свойству и валидатор, который нашел ошибку.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объекты `ValidationError` попадают в результат `Bitrix\Main\Validation\ValidationResult`, который возвращает сервис [ValidationService](../validation-service/index.md). Как и [Error](../../error/index.md), ошибка хранит сообщение и код, а еще — валидатор, который ее нашел. Метод [getFailedValidator](get-failed-validator.md) возвращает этот валидатор.

Код ошибки показывает путь к свойству, которое не прошло проверку, например `unit.code`. Сервис собирает путь методом [setCode](set-code.md). Правила для кодов — в разделе [Коды ошибок](../validation-service/index.md#codes) страницы `ValidationService`.

Создавайте `ValidationError` в своем валидаторе или атрибуте. Чтобы код приложения мог узнать, какой валидатор нашел ошибку, передайте валидатор в аргументе `failedValidator` конструктора. Пример своего валидатора — в статье [Валидация](../../../../framework/validation.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getFailedValidator](get-failed-validator.md) | Возвращает валидатор, который нашел ошибку | |
| [setFailedValidator](set-failed-validator.md) | Задает валидатор, который нашел ошибку | |
| [setCode](set-code.md) | Добавляет имя свойства или ключ в начало кода ошибки | |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\Error](../../error/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct($message, $code = 0, $customData = null, ?ValidatorInterface $failedValidator = null)` | Четвертым параметром принимает валидатор [Bitrix\Main\Validation\Validator\ValidatorInterface](../validator/validator-interface/index.md). Без него метод [getFailedValidator](get-failed-validator.md) возвращает `null`. Валидаторы ядра передают себя именованным аргументом `failedValidator: $this` |

### Унаследованные методы {#inherited-methods}

Методы [getCode](../../error/get-code.md), [getMessage](../../error/get-message.md), [getLocalizableMessage](../../error/get-localizable-message.md), [getCustomData](../../error/get-custom-data.md), [jsonSerialize](../../error/json-serialize.md) и [createFromThrowable](../../error/create-from-throwable.md) работают как в классе [Error](../../error/index.md). Валидатор не попадает в массив из метода `jsonSerialize`. Метод `createFromThrowable` создает ошибку без валидатора.

## Примеры

**Пример.** Валидатор `DemoUnitCodeValidator` проверяет код единицы измерения и создает ошибку со ссылкой на себя. Код вызывает валидатор и выводит код, текст ошибки и класс валидатора:

```php
<?php
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;
use Bitrix\Main\Validation\Validator\ValidatorInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitCodeValidator implements ValidatorInterface
{
    public function validate(mixed $value): ValidationResult
    {
        $result = new ValidationResult();

        if (!is_string($value) || !preg_match('/^[a-z]{1,5}$/', $value))
        {
            $result->addError(new ValidationError(
                'Код единицы должен содержать от одной до пяти латинских букв',
                'UNIT_CODE_INVALID',
                failedValidator: $this
            ));
        }

        return $result;
    }
}

$result = (new DemoUnitCodeValidator())->validate('Kg1');

foreach ($result->getErrors() as $error)
{
    echo $error->getCode() . ' — ' . $error->getMessage() . PHP_EOL;
    echo get_class($error->getFailedValidator()) . PHP_EOL;
}
```

Код выведет:

```text
UNIT_CODE_INVALID — Код единицы должен содержать от одной до пяти латинских букв
DemoUnitCodeValidator
```

## Смотрите также

- [ValidationService](../validation-service/index.md)
- [Error](../../error/index.md)
- [Валидация](../../../../framework/validation.md)
