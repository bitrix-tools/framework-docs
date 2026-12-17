---
title: Задать валидатор ошибки ValidationError::setFailedValidator
description: Метод ValidationError::setFailedValidator записывает в ошибку валидатор, который ее нашел, и возвращает объект ошибки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationError::setFailedValidator` записывает в ошибку валидатор, который ее нашел. Метод нужен, если ошибку создали без валидатора, а валидатор стал известен позже. Если валидатор известен при создании ошибки, передайте его сразу в аргументе `failedValidator` конструктора.

Атрибуты свойств ядра на основе `Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute`, например `PositiveNumber` и `Length`, вызывают метод сами. Если у такого атрибута задан параметр `errorMessage`, атрибут создает ошибку со своим текстом и записывает в нее первый валидатор, который нашел ошибку. Атрибуты `ElementsType`, `PhoneOrEmail` и атрибуты класса не вызывают метод.

Сигнатура метода в классе `Bitrix\Main\Validation\ValidationError`:

```php
public function setFailedValidator(ValidatorInterface $failedValidator): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| failedValidator\* | `Bitrix\Main\Validation\Validator\ValidatorInterface` | Задает валидатор, который нашел ошибку |

## Возвращаемое значение

Метод возвращает объект ошибки, поэтому вызов можно продолжить цепочкой.

## Особенности

Метод заменяет валидатор, который уже записан в ошибку. Параметр не принимает `null`, поэтому убрать валидатор из ошибки методом нельзя.

## Примеры

**Пример.** Код создает ошибку без валидатора, затем записывает в нее валидатор `MinValidator` и выводит класс валидатора:

```php
<?php
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\Validator\MinValidator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$error = new ValidationError('Вес должен быть больше нуля', 'weight');
var_dump($error->getFailedValidator());

$error->setFailedValidator(new MinValidator(1));
echo get_class($error->getFailedValidator());
```

Код выведет `NULL` и `Bitrix\Main\Validation\Validator\MinValidator`.

## Смотрите также

- [ValidationError::getFailedValidator](get-failed-validator.md)
- [ValidationError](index.md)
