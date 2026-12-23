---
title: Зарегистрировать обработчик в PHP ExceptionHandler::initialize
description: Метод ExceptionHandler::initialize настраивает error_reporting, регистрирует обработчик ошибок, исключений и завершения скрипта и запоминает функции, которые создают вывод сообщения и журнал ошибок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::initialize` регистрирует обработчик в PHP. После вызова PHP передает обработчику ошибки, необработанные исключения и фатальные ошибки.

Ядро вызывает метод у обработчика приложения в конструкторе [Application](../../application/index.md). Вызывать метод в коде модуля не нужно.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function initialize($exceptionHandlerOutputCreator, $exceptionHandlerLogCreator = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| exceptionHandlerOutputCreator\* | `callable` | Задает функцию без аргументов, которая возвращает объект вывода сообщения с интерфейсом [`Bitrix\Main\Diag\IExceptionHandlerOutput`](../i-exception-handler-output/index.md). Ядро передает [Application::createExceptionHandlerOutput](../../application/create-exception-handler-output.md) |
| exceptionHandlerLogCreator | `callable` или `null` | Задает функцию без аргументов, которая возвращает журнал ошибок — наследника [`Bitrix\Main\Diag\ExceptionHandlerLog`](../exception-handler-log/index.md) — или `null`. Ядро передает [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md). По умолчанию — `null`, журнала нет |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод выполняет шаги по порядку.

1. Вызывает защищенный метод `initializeEnvironment`. В режиме отладки он задает `error_reporting` по типам из [setHandledErrorsTypes](set-handled-errors-types.md) и включает `display_errors`, `display_startup_errors` и `report_memleaks`. Без режима отладки он оставляет в `error_reporting` только типы `E_ERROR` и `E_PARSE`. На сайте ядро после `initialize` задает `error_reporting` заново в файле `bitrix/modules/main/include.php` — по настройке «Режим вывода ошибок (error_reporting)» модуля `main`.
2. Запоминает обе функции. Обработчик вызывает их при первой записи в журнал и при первом выводе сообщения, а не во время `initialize`.
3. Резервирует 64 КБ памяти, если код вызвал [setOverflowMemoryCatching](set-overflow-memory-catching.md) с `true`.
4. Регистрирует [handleError](handle-error.md) функцией `set_error_handler` только для типов из [setHandledErrorsTypes](set-handled-errors-types.md), [handleException](handle-exception.md) — функцией `set_exception_handler`, [handleFatalError](handle-fatal-error.md) — функцией `register_shutdown_function`.
5. Настраивает проверки `assert` функцией `assert_options`. В режиме отладки включает проверки и передает неудачные в [handleAssertion](handle-assertion.md). Без режима отладки выключает проверки.

Повторный вызов у того же объекта ничего не делает. Задавайте режим отладки, типы ошибок из [setHandledErrorsTypes](set-handled-errors-types.md) и резерв памяти до вызова `initialize`. Метод применяет их к PHP один раз. Обработчик читает остальные параметры при каждой ошибке.

Объекты из [setHandlerLog](set-handler-log.md) и [setHandlerOutput](set-handler-output.md) важнее функций. Обработчик вызывает функцию, только если объекта еще нет. Если функция журнала вернула `null`, обработчик вызовет ее снова при следующей записи.

Метод заменяет обработчики ошибок и исключений, которые зарегистрировало ядро. Функции `restore_error_handler` и `restore_exception_handler` восстанавливают прежние обработчики. Функцию завершения скрипта отменить нельзя. Она сработает при завершении скрипта, но без фатальной ошибки ничего не сделает.

## Примеры

**Пример.** Код регистрирует отдельный обработчик с журналом в памяти и вызывает уведомление `E_USER_NOTICE`. Блок `finally` возвращает обработчики ядра, `error_reporting` и настройку `assert`:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\ExceptionHandlerLog;
use Bitrix\Main\Diag\ExceptionHandlerOutput;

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
$handler->setHandledErrorsTypes(E_ALL);

$errorReporting = error_reporting();
$assertActive = assert_options(ASSERT_ACTIVE);

$handler->initialize(
    function ()
    {
        return new ExceptionHandlerOutput();
    },
    function () use ($log)
    {
        return $log;
    }
);

try
{
    trigger_error('Unit cache is stale', E_USER_NOTICE);

    echo implode("\n", $log->records);
}
finally
{
    restore_error_handler();
    restore_exception_handler();
    error_reporting($errorReporting);
    assert_options(ASSERT_ACTIVE, $assertActive);
}
```

Код выведет `LOW_PRIORITY_ERROR: Unit cache is stale`.

Функция `trigger_error` вызвала [handleError](handle-error.md). Уведомление не входит в типы по умолчанию для [setExceptionErrorsTypes](set-exception-errors-types.md), поэтому обработчик записал его в журнал и не выбросил исключение.

## Смотрите также

- [ExceptionHandler::setHandledErrorsTypes](set-handled-errors-types.md)
- [ExceptionHandler::setHandlerLog](set-handler-log.md)
- [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md)
- [Application::createExceptionHandlerOutput](../../application/create-exception-handler-output.md)
