---
title: Задать тип ошибки для assert ExceptionHandler::setAssertionErrorType
description: Метод ExceptionHandler::setAssertionErrorType задает тип ошибки, который получает исключение ErrorException при неудачной проверке assert.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setAssertionErrorType` задает тип ошибки для неудачной проверки `assert`. Ядро вызывает метод со значением параметра `assertion_error_type` секции `exception_handling` файла `.settings.php`, если это целое число.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setAssertionErrorType($assertionErrorType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| assertionErrorType\* | `int` | Задает тип ошибки — константу `E_*`, например `E_USER_WARNING`. По умолчанию — `E_USER_ERROR`, число `256` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод [handleAssertion](handle-assertion.md) создает исключение `\ErrorException` и передает тип ошибки в его поле `severity`. Метод исключения `getSeverity` возвращает это значение. Тип не влияет на выбор между исключением и записью в журнал. Этот выбор задает метод [setAssertionThrowsException](set-assertion-throws-exception.md).

## Примеры

**Пример.** Код задает тип `E_USER_WARNING` и передает отдельному обработчику неудачную проверку:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = new ExceptionHandler();
$handler->setAssertionErrorType(E_USER_WARNING);

try
{
    $handler->handleAssertion('/local/modules/vendor.units/lib/import.php', 30, 'Rate must be positive');
}
catch (\ErrorException $exception)
{
    var_dump($exception->getSeverity() === E_USER_WARNING);
}
```

Код выведет `bool(true)`.

## Смотрите также

- [ExceptionHandler::handleAssertion](handle-assertion.md)
- [ExceptionHandler::setAssertionThrowsException](set-assertion-throws-exception.md)
