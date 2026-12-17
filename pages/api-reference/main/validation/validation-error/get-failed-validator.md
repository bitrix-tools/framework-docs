---
title: Получить валидатор ошибки ValidationError::getFailedValidator
description: Метод ValidationError::getFailedValidator возвращает валидатор, который нашел ошибку, или null, если ошибку создали без валидатора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationError::getFailedValidator` возвращает валидатор, который нашел ошибку. По классу валидатора код приложения может определить причину ошибки без разбора текста сообщения.

Сигнатура метода в классе `Bitrix\Main\Validation\ValidationError`:

```php
public function getFailedValidator(): ?ValidatorInterface
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\Validator\ValidatorInterface`, например `MinValidator` или `LengthValidator` из пространства имен `Bitrix\Main\Validation\Validator`.

Метод возвращает `null`, если ошибку создали без валидатора и валидатор не задали методом [setFailedValidator](set-failed-validator.md). Так бывает:

- у ошибки о неинициализированном свойстве, которую добавляет сервис [ValidationService](../validation-service/index.md#traversal),
- у ошибки атрибута класса `OnlyOneOfPropertyRequired` и атрибута свойства `ElementsType`,
- у ошибки атрибута класса `AtLeastOnePropertyNotEmpty`, если в объекте нет перечисленных свойств или ни одно из них не инициализировано. Если свойства есть, но все пустые, ошибка хранит валидатор `AtLeastOneNotEmptyValidator`,
- у ошибки со своим текстом из параметра `errorMessage` атрибутов `AtLeastOnePropertyNotEmpty`, `OnlyOneOfPropertyRequired`, `ElementsType` и `PhoneOrEmail`,
- у ошибки, которую создал метод `createFromThrowable`.

## Особенности

Если у атрибута свойства задан параметр `errorMessage`, атрибут заменяет ошибки своих валидаторов одной ошибкой со своим текстом. Атрибуты на основе `Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute`, например `PositiveNumber` и `Length`, записывают в эту ошибку первый валидатор, который нашел ошибку. Атрибуты `ElementsType` и `PhoneOrEmail` не записывают в нее валидатор.

## Примеры

**Пример.** Код проверяет DTO сервисом валидации и выводит для каждой ошибки код и класс валидатора. У свойства `weight` атрибут `PositiveNumber` задает свой текст ошибки. У свойства `unit` нет значения:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\Length;
use Bitrix\Main\Validation\Rule\PositiveNumber;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoProduct
{
    #[PositiveNumber(errorMessage: 'Вес должен быть больше нуля')]
    public int $weight = 0;

    #[Length(min: 2, max: 5)]
    public string $code = 'product';

    public string $unit;
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$result = $validationService->validate(new DemoProduct());

foreach ($result->getErrors() as $error)
{
    $validator = $error->getFailedValidator();
    echo $error->getCode() . ' — ' . ($validator ? get_class($validator) : 'null') . PHP_EOL;
}
```

Код выведет:

```text
weight — Bitrix\Main\Validation\Validator\MinValidator
code — Bitrix\Main\Validation\Validator\LengthValidator
unit — null
```

## Смотрите также

- [ValidationError::setFailedValidator](set-failed-validator.md)
- [ValidationService::validate](../validation-service/validate.md)
