---
title: Обработать фатальную ошибку ExceptionHandler::handleFatalError
description: Метод ExceptionHandler::handleFatalError при завершении скрипта проверяет последнюю ошибку PHP. Если она фатальная, метод пишет ее в журнал ошибок, показывает сообщение и завершает скрипт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::handleFatalError` обрабатывает фатальную ошибку при завершении скрипта. PHP не передает фатальные ошибки, например нехватку памяти, в обработчик ошибок. Метод [initialize](initialize.md) регистрирует `handleFatalError` функцией `register_shutdown_function`, и PHP вызывает его при завершении любого скрипта.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function handleFatalError()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод выполняет шаги по порядку.

1. Освобождает резерв памяти из [setOverflowMemoryCatching](set-overflow-memory-catching.md).
2. Читает последнюю ошибку функцией `error_get_last`. Если ошибки нет, метод ничего не делает.
3. Проверяет тип ошибки. Метод продолжает, только если тип — `E_ERROR`, `E_USER_ERROR`, `E_PARSE`, `E_CORE_ERROR`, `E_COMPILE_ERROR` или `E_RECOVERABLE_ERROR` и входит в маску [setHandledErrorsTypes](set-handled-errors-types.md).
4. Создает исключение `\ErrorException` с текстом, типом, файлом и строкой ошибки и передает его в [handleException](handle-exception.md) с типом записи `ExceptionHandlerLog::FATAL`. Метод `handleException` пишет запись в журнал, показывает сообщение и завершает скрипт.

## Примеры

**Пример.** Код очищает последнюю ошибку PHP и вызывает метод отдельного обработчика. Ошибки нет, поэтому метод ничего не записал в журнал:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\ExceptionHandlerLog;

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

$log = new DemoMemoryLog();
$handler = new ExceptionHandler();
$handler->setHandlerLog($log);

error_clear_last();

$handler->handleFatalError();

echo 'Records: ' . count($log->records);
```

Код выведет `Records: 0`.

Пример не вызывает фатальную ошибку. После фатальной ошибки PHP завершил бы скрипт, и ошибку обработал бы обработчик приложения, а не объект из примера.

## Смотрите также

- [ExceptionHandler::handleException](handle-exception.md)
- [ExceptionHandler::setOverflowMemoryCatching](set-overflow-memory-catching.md)
- [ExceptionHandler::setHandledErrorsTypes](set-handled-errors-types.md)
