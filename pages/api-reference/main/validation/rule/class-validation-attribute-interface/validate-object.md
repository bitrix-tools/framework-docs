---
title: Проверить объект ClassValidationAttributeInterface::validateObject
description: Метод ClassValidationAttributeInterface::validateObject проверяет объект, над классом которого стоит атрибут, и возвращает ValidationResult.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ClassValidationAttributeInterface::validateObject` проверяет объект целиком. Сервис [ValidationService](../../validation-service/index.md) вызывает метод после проверки свойств объекта.

Сигнатура метода в интерфейсе `Bitrix\Main\Validation\Rule\ClassValidationAttributeInterface`:

```php
public function validateObject(object $object): ValidationResult;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| object\* | `object` | Задает объект, над классом которого стоит атрибут |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\ValidationResult` — наследник [Result](../../../result/index.md). Если объект прошел проверку, результат не содержит ошибок.

## Особенности

- Сервис передает в метод весь объект, в том числе свойства, которые не прошли проверку или не инициализированы. Перед чтением свойства проверяйте, инициализировано ли оно. Атрибуты ядра делают это через `ReflectionProperty::isInitialized`.
- Сервис вызывает метод, даже если в свойствах объекта уже нашлись ошибки. Ошибки атрибутов класса идут в результате после ошибок свойств.
- Сервис не меняет код ошибки атрибута у проверяемого объекта. Если атрибут не задал код, код равен `0`.

## Примеры

**Пример.** Код вызывает атрибут ядра `AtLeastOnePropertyNotEmpty` напрямую, без сервиса. Атрибут проверяет, что у контакта заполнен адрес email или телефон. Параметр `showPropertyNames` добавляет имена свойств в текст ошибки:

```php
<?php
use Bitrix\Main\Validation\Rule\AtLeastOnePropertyNotEmpty;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoContact
{
    public function __construct(
        public readonly ?string $email = null,
        public readonly ?string $phone = null,
    )
    {
    }
}

$attribute = new AtLeastOnePropertyNotEmpty(['email', 'phone'], showPropertyNames: true);

var_dump($attribute->validateObject(new DemoContact(email: 'info@example.ru'))->isSuccess());
echo $attribute->validateObject(new DemoContact())->getErrors()[0]->getMessage();
```

Код выведет:

```text
bool(true)
Не заполнено значение хотя бы одного обязательного поля: email, phone
```

## Смотрите также

- [ValidationService::validate](../../validation-service/validate.md)
- [AbstractClassValidationAttribute](../abstract-class-validation-attribute/index.md)
- [ValidationError](../../validation-error/index.md)
