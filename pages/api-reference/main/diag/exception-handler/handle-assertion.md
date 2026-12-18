---
title: Обработать неудачную проверку assert ExceptionHandler::handleAssertion
description: Метод ExceptionHandler::handleAssertion превращает неудачную проверку assert в исключение ErrorException. Метод выбрасывает исключение или пишет его в журнал ошибок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::handleAssertion` обрабатывает неудачную проверку `assert`. Метод создает исключение `\ErrorException` и выбрасывает его или пишет в журнал ошибок. В режиме отладки метод [initialize](initialize.md) регистрирует `handleAssertion` функцией `assert_options` с ключом `ASSERT_CALLBACK`, и PHP вызывает его сам.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function handleAssertion($file, $line, $message)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file\* | `string` | Передает путь к файлу с проверкой |
| line\* | `int` | Передает номер строки |
| message\* | `string` | Передает текст для исключения |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\ErrorException` | Параметр [setAssertionThrowsException](set-assertion-throws-exception.md) равен `true`. Это значение по умолчанию |

## Особенности

Исключение получает текст из `message`, код `0`, тип ошибки из [setAssertionErrorType](set-assertion-error-type.md) в поле `severity`, файл и строку. Если параметр [setAssertionThrowsException](set-assertion-throws-exception.md) равен `false`, метод пишет исключение в журнал с типом `ExceptionHandlerLog::ASSERTION`.

В PHP 8 функция из `ASSERT_CALLBACK` получает `null` третьим аргументом, а описание проверки — четвертым. Метод не читает четвертый аргумент. Поэтому при вызове из PHP исключение получает пустой текст. PHP при этом выдает предупреждение `Deprecated` о передаче `null` в конструктор `\ErrorException`. Если включена настройка `assert.exception`, после вызова PHP выбрасывает свое исключение `AssertionError` с описанием проверки. Код получает исключение `\ErrorException` из метода через `getPrevious` у `AssertionError`. Если настройка выключена, код получает `\ErrorException` с пустым текстом. Запись в журнале тоже получает пустой текст.

## Примеры

**Пример.** Код передает отдельному обработчику неудачную проверку и перехватывает исключение:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = new ExceptionHandler();

try
{
    $handler->handleAssertion('/local/modules/vendor.units/lib/import.php', 30, 'Rate must be positive');
}
catch (\ErrorException $exception)
{
    echo $exception->getMessage() . ', severity ' . $exception->getSeverity();
}
```

Код выведет `Rate must be positive, severity 256`.

Тип `256` — константа `E_USER_ERROR`, тип ошибки по умолчанию.

## Смотрите также

- [ExceptionHandler::setAssertionThrowsException](set-assertion-throws-exception.md)
- [ExceptionHandler::setAssertionErrorType](set-assertion-error-type.md)
- [ExceptionHandler::setDebugMode](set-debug-mode.md)
