---
title: Обработать необработанное исключение ExceptionHandler::handleException
description: Метод ExceptionHandler::handleException пишет исключение в журнал ошибок, показывает сообщение об ошибке и завершает скрипт. PHP вызывает метод для исключения, которое никто не перехватил.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::handleException` пишет исключение в журнал ошибок, показывает сообщение об ошибке и завершает скрипт. Метод [initialize](initialize.md) регистрирует его функцией `set_exception_handler`, и PHP вызывает его для исключения, которое никто не перехватил.

Чтобы записать перехваченное исключение, вызывайте метод [writeToLog](write-to-log.md), а не `handleException`. Метод `writeToLog` не завершает скрипт.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function handleException($exception, $logType = ExceptionHandlerLog::UNCAUGHT_EXCEPTION)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| exception\* | `\Throwable` | Передает исключение или ошибку `\Error` |
| logType | `int` | Задает тип записи в журнале — константу [ExceptionHandlerLog](../exception-handler-log/index.md). По умолчанию — `ExceptionHandlerLog::UNCAUGHT_EXCEPTION`. Список типов — в разделе [Типы записей журнала](index.md#log-types) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод не возвращает значение, потому что завершает скрипт функцией `die`.

## Особенности

Метод выполняет три шага.

1. Пишет исключение в журнал через [writeToLog](write-to-log.md) с типом `logType`. Если журнала нет, метод пропускает запись.
2. Получает объект вывода из [setHandlerOutput](set-handler-output.md) или функции из [initialize](initialize.md) и вызывает его метод `renderExceptionMessage` с признаком режима отладки.
3. Завершает скрипт функцией `die`. После этого PHP выполняет функции из `register_shutdown_function`.

Если объекта вывода нет, второй шаг завершится ошибкой `\Error` с сообщением `Call to a member function renderExceptionMessage() on null`. К этому моменту метод уже записал исключение в журнал. У обработчика приложения объект вывода есть всегда.

Метод [handleFatalError](handle-fatal-error.md) вызывает этот метод с типом `ExceptionHandlerLog::FATAL`.

## Примеры

**Пример.** Код задает отдельному обработчику журнал в памяти и объект вывода `DemoOutput`. Объект выводит и сообщение, и записи журнала, потому что после вызова `handleException` скрипт завершится:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\ExceptionHandlerLog;
use Bitrix\Main\Diag\IExceptionHandlerOutput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryLog extends ExceptionHandlerLog
{
    public array $records = [];

    public function initialize(array $options)
    {
    }

    public function write($exception, $logType)
    {
        $this->records[] = static::logTypeToString($logType) . ': ' . $exception->getMessage();
    }
}

class DemoOutput implements IExceptionHandlerOutput
{
    public function __construct(private DemoMemoryLog $log)
    {
    }

    public function renderExceptionMessage($exception, $debug = false)
    {
        echo 'Import failed: ' . $exception->getMessage() . "\n";
        echo 'Log: ' . implode('; ', $this->log->records) . "\n";
    }
}

$log = new DemoMemoryLog();
$handler = new ExceptionHandler();
$handler->setHandlerLog($log);
$handler->setHandlerOutput(new DemoOutput($log));

$handler->handleException(new \RuntimeException('Unit kg not found'));

echo 'This line is not printed';
```

Код выведет:

```text
Import failed: Unit kg not found
Log: UNCAUGHT_EXCEPTION: Unit kg not found
```

Последняя строка кода не выполнилась, потому что метод завершил скрипт.

## Смотрите также

- [ExceptionHandler::writeToLog](write-to-log.md)
- [ExceptionHandler::setHandlerOutput](set-handler-output.md)
- [ExceptionHandler::setDebugMode](set-debug-mode.md)
