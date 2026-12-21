---
title: ValidatorInterface — валидатор значения
description: Интерфейс Bitrix\Main\Validation\Validator\ValidatorInterface описывает валидатор — объект, который проверяет одно значение и возвращает ValidationResult с ошибками.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Validator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `ValidatorInterface` описывает валидатор. Валидатор проверяет одно значение методом [validate](validate.md) и возвращает результат с ошибками. Валидатор не знает, откуда взялось значение — из свойства объекта, параметра действия или массива.

Валидаторы используют двумя способами:

- вызывают напрямую, когда нужно проверить одно значение без DTO и атрибутов,
- возвращают из метода `getValidators` своего атрибута-наследника [AbstractPropertyValidationAttribute](../../rule/abstract-property-validation-attribute/index.md). Атрибут вызывает валидаторы, а сервис [ValidationService](../../validation-service/index.md) добавляет к ошибкам путь к свойству.

Реализуйте интерфейс, если готовых валидаторов ядра не хватает. Пример своего валидатора — на странице метода [validate](validate.md).

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validate](validate.md) | Проверяет значение и возвращает результат с ошибками | |

## Валидаторы ядра {#implementations}

Валидаторы ядра лежат в пространстве имен `Bitrix\Main\Validation\Validator`. Каждый из них передает себя в ошибку `ValidationError`, поэтому метод [getFailedValidator](../../validation-error/get-failed-validator.md) ошибки возвращает валидатор.

| Валидатор | Что проверяет | Какие атрибуты его подключают |
| --- | --- | --- |
| `NotEmptyValidator` | Значение не пустое | `NotEmpty` |
| `LengthValidator` | Длина строки в границах `min` и `max` | `Length` |
| `MinValidator` | Значение не меньше `min` | `Min`, `Range`, `PositiveNumber` |
| `MaxValidator` | Значение не больше `max` | `Max`, `Range` |
| `EmailValidator` | Значение — адрес email | `Email`, `PhoneOrEmail` |
| `PhoneValidator` | Значение — номер телефона | `Phone`, `PhoneOrEmail` |
| `InArrayValidator` | Значение входит в список допустимых | `InArray` |
| `JsonValidator` | Значение — строка JSON | `Json` |
| `RegExpValidator` | Значение подходит под регулярное выражение | `RegExp` |
| `UrlValidator` | Значение — адрес URL | `Url` |
| `AtLeastOneNotEmptyValidator` | Хотя бы один элемент массива не пустой | `AtLeastOnePropertyNotEmpty` |

Параметры конструкторов валидаторов — в разделе «Доступные атрибуты и валидаторы» статьи [Валидация](../../../../../framework/validation.md).

## Примеры

**Пример.** Код проверяет пустую строку двумя валидаторами ядра без атрибутов и выводит класс валидатора и текст каждой ошибки:

```php
<?php
use Bitrix\Main\Validation\Validator\LengthValidator;
use Bitrix\Main\Validation\Validator\NotEmptyValidator;
use Bitrix\Main\Validation\Validator\ValidatorInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

/** @var ValidatorInterface[] $validators */
$validators = [
    new NotEmptyValidator(),
    new LengthValidator(min: 2),
];

foreach ($validators as $validator)
{
    foreach ($validator->validate('')->getErrors() as $error)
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
```

## Смотрите также

- [ValidationError](../../validation-error/index.md)
- [ValidationService](../../validation-service/index.md)
- [AbstractPropertyValidationAttribute](../../rule/abstract-property-validation-attribute/index.md)
- [Валидация](../../../../../framework/validation.md)
