---
title: Проверить значение параметра ValidationService::validateParameter
description: Метод ValidationService::validateParameter проверяет значение по атрибутам валидации у параметра функции или метода.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationService::validateParameter` проверяет значение по атрибутам валидации у параметра функции или метода. В своем коде метод нужен, если вы вызываете функции через рефлексию.

Для действий контроллера ядро само вызывает этот метод, когда подбирает значения параметров с объявленным типом. Ядро не проверяет так параметры без типа, перечисления и значения по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Validation\ValidationService`:

```php
public function validateParameter(ReflectionParameter $parameter, mixed $value): ValidationResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | `ReflectionParameter` | Задает параметр, атрибуты которого нужно проверить |
| value\* | `mixed` | Задает значение, которое нужно проверить |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\ValidationResult`. Если ошибок нет, метод `isSuccess` возвращает `true`. Код ошибки — имя параметра. Если у параметра есть атрибут `Validatable`, код содержит путь к свойству вложенного объекта, например `unit.code`.

## Исключения

#|
|| Исключение | Когда возникает ||
|| `Bitrix\Main\ArgumentException` | Возникает в трех случаях:

- у параметра есть атрибут `Validatable`, а значение — не объект и не `null`,
- у параметра есть атрибут `Validatable(iterable: true)`, а значение — не `null` и не набор, который можно обойти в цикле,
- один из элементов набора с атрибутом `Validatable(iterable: true)` — не объект.

||
|#

Сами атрибуты тоже могут выбрасывать исключения.

## Особенности

- Метод не сравнивает значение с типом параметра, а проверяет только атрибуты.
- Если у параметра нет атрибута `Validatable`, метод не проверяет атрибуты внутри объекта-значения. Чтобы проверить их, передайте объект в метод [validate](validate.md).
- Метод не принимает группу и проверяет все атрибуты параметра, в том числе атрибуты с группами.
- Если несколько атрибутов нашли ошибки, ошибка следующего атрибута заменяет ошибку предыдущего. Если предыдущий атрибут нашел больше ошибок, чем следующий, лишние ошибки предыдущего остаются в результате.

## Примеры

**Пример.** Код проверяет два значения по атрибуту `PositiveNumber` у параметра функции:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\PositiveNumber;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$setWeight = static function (
    #[PositiveNumber(errorMessage: 'Вес должен быть больше нуля')]
    int $weight
): void
{
};

$parameter = (new ReflectionFunction($setWeight))->getParameters()[0];
$validationService = ServiceLocator::getInstance()->get('main.validation.service');

var_dump($validationService->validateParameter($parameter, 10)->isSuccess());

$error = $validationService->validateParameter($parameter, -5)->getErrors()[0];
echo $error->getCode() . ' — ' . $error->getMessage();
```

Код выведет:

```text
bool(true)
weight — Вес должен быть больше нуля
```

## Смотрите также

- [ValidationService::validate](validate.md)
- [Валидация](../../../../framework/validation.md)
