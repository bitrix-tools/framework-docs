---
title: ExceptionHandler — обработчик ошибок и исключений
description: Класс Bitrix\Main\Diag\ExceptionHandler перехватывает ошибки PHP, необработанные исключения и фатальные ошибки, пишет их в журнал ошибок и показывает сообщение об ошибке. Ядро создает обработчик по секции exception_handling файла .settings.php.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ExceptionHandler` — обработчик ошибок и исключений ядра. Он превращает ошибки PHP в исключения `\ErrorException`, пишет ошибки в журнал ошибок и показывает сообщение, если исключение никто не перехватил.

Ядро само создает обработчик. Конструктор [Application](../../application/index.md) создает объект, передает ему параметры секции `exception_handling` файла `.settings.php`, вызывает [initialize](initialize.md) и регистрирует объект в [ServiceLocator](../../di/service-locator/index.md) под именем `exceptionHandler`. Подробнее о параметрах секции — в статье [Конфигурация ядра](../../../../framework/settings.md#exception-handling).

Метод [Application::getExceptionHandler](../../application/get-exception-handler.md) возвращает текущий обработчик. В коде приложения обычно нужен только метод [writeToLog](write-to-log.md). Он пишет в журнал исключение, которое код перехватил сам:

```php
use Bitrix\Main\Application;

try
{
    $importer->run();
}
catch (\Throwable $exception)
{
    Application::getInstance()->getExceptionHandler()->writeToLog($exception);
}
```

Остальные методы настраивают обработчик. Методы `handle*` PHP вызывает сам. Не вызывайте set-методы у обработчика приложения. Ядро уже настроило его по `.settings.php`, и правка затронет весь запрос. Повторный вызов [initialize](initialize.md) у обработчика приложения ничего не делает.

**Пример.** Код создает отдельный обработчик с журналом в памяти, передает ему две ошибки и исключение. Обработчик записывает предупреждение в журнал, а для ошибки `E_USER_ERROR` выбрасывает исключение:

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

$handler->handleError(E_USER_WARNING, 'Unit cache is stale', '/local/modules/vendor.units/lib/import.php', 12);

try
{
    $handler->handleError(E_USER_ERROR, 'Unit kg not found', '/local/modules/vendor.units/lib/import.php', 20);
}
catch (\ErrorException $exception)
{
    echo 'Exception: ' . $exception->getMessage() . "\n";
}

$handler->writeToLog(new \RuntimeException('Rate is invalid'), ExceptionHandlerLog::CAUGHT_EXCEPTION);

echo implode("\n", $log->records);
```

Код выведет:

```text
Exception: Unit kg not found
LOW_PRIORITY_ERROR: Unit cache is stale
CAUGHT_EXCEPTION: Rate is invalid
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает обработчик с параметрами по умолчанию | |
| [setDebugMode](set-debug-mode.md) | Включает или выключает режим отладки | |
| [setOverflowMemoryCatching](set-overflow-memory-catching.md) | Включает резерв памяти для обработки ошибки нехватки памяти | |
| [setHandledErrorsTypes](set-handled-errors-types.md) | Задает типы ошибок, которые перехватывает обработчик | |
| [getTrackModules](get-track-modules.md) | Возвращает список модулей, в файлах которых обработчик отслеживает ошибки | |
| [setTrackModules](set-track-modules.md) | Задает список модулей, в файлах которых обработчик отслеживает ошибки | |
| [setAssertionErrorType](set-assertion-error-type.md) | Задает тип ошибки для неудачной проверки `assert` | |
| [setAssertionThrowsException](set-assertion-throws-exception.md) | Задает, выбрасывать ли исключение при неудачной проверке `assert` | |
| [setExceptionErrorsTypes](set-exception-errors-types.md) | Задает типы ошибок, для которых обработчик выбрасывает исключение | |
| [setIgnoreSilence](set-ignore-silence.md) | Задает, обрабатывать ли ошибки под оператором `@` | |
| [setHandlerLog](set-handler-log.md) | Задает журнал ошибок | |
| [setHandlerOutput](set-handler-output.md) | Задает объект, который показывает сообщение об ошибке | |
| [initialize](initialize.md) | Регистрирует обработчик в PHP | |
| [handleException](handle-exception.md) | Пишет исключение в журнал, показывает сообщение и завершает скрипт | |
| [handleError](handle-error.md) | Обрабатывает ошибку PHP | |
| [handleAssertion](handle-assertion.md) | Обрабатывает неудачную проверку `assert` | |
| [handleFatalError](handle-fatal-error.md) | Обрабатывает фатальную ошибку при завершении скрипта | |
| [writeToLog](write-to-log.md) | Пишет исключение в журнал ошибок | |

## Как ядро настраивает обработчик {#settings}

Конструктор приложения читает секцию `exception_handling` и вызывает методы обработчика. Если тип параметра не совпадает с типом из таблицы, ядро пропускает параметр, и обработчик сохраняет значение по умолчанию.

| Параметр секции | Тип | Метод обработчика |
| --- | --- | --- |
| `debug` | `bool` | [setDebugMode](set-debug-mode.md). Ядро вызывает метод всегда, по умолчанию с `false` |
| `track_modules` | `array` | [setTrackModules](set-track-modules.md), если массив не пустой |
| `handled_errors_types` | `int` | [setHandledErrorsTypes](set-handled-errors-types.md) |
| `exception_errors_types` | `int` | [setExceptionErrorsTypes](set-exception-errors-types.md) |
| `ignore_silence` | `bool` | [setIgnoreSilence](set-ignore-silence.md) |
| `assertion_throws_exception` | `bool` | [setAssertionThrowsException](set-assertion-throws-exception.md) |
| `assertion_error_type` | `int` | [setAssertionErrorType](set-assertion-error-type.md) |
| `log` | `array` | Ядро не создает журнал сразу. Метод [initialize](initialize.md) получает функцию [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md), и она создает журнал по ключу `log` при первой записи |

Ядро не вызывает метод [setOverflowMemoryCatching](set-overflow-memory-catching.md). Параметра для него в секции нет.

Ядро создает объект вывода сообщения тоже при первом вызове — методом [Application::createExceptionHandlerOutput](../../application/create-exception-handler-output.md). Для запросов через браузер приложение [HttpApplication](../../http-application/index.md) создает объект `Bitrix\Main\Diag\HttpExceptionHandlerOutput`. Объект отвечает кодом 500 и при выключенном режиме отладки подключает файл `/error.php`, если файл есть в корне сайта. Подробнее — в разделе [Своя страница ошибки](../../../../framework/settings.md#error-page).

## Журнал ошибок и вывод сообщения {#log-and-output}

Обработчик сам не пишет в файл и не формирует текст ошибки. Он передает исключение двум объектам.

| Объект | Класс | Что делает |
| --- | --- | --- |
| Журнал ошибок | Наследник `Bitrix\Main\Diag\ExceptionHandlerLog` | Метод `write($exception, $logType)` записывает исключение. Ядро по умолчанию создает `Bitrix\Main\Diag\FileExceptionHandlerLog`, который пишет в файл через [FileLogger](../file-logger/index.md) |
| Вывод сообщения | Класс с интерфейсом [`Bitrix\Main\Diag\IExceptionHandlerOutput`](../i-exception-handler-output/index.md) | Метод `renderExceptionMessage($exception, $debug)` показывает сообщение. Класс `Bitrix\Main\Diag\ExceptionHandlerOutput` в режиме отладки выводит текст исключения и стек вызовов, иначе — короткое сообщение «При выполнении скрипта возникла ошибка» со ссылкой на настройки `.settings.php` |

Методы [setHandlerLog](set-handler-log.md) и [setHandlerOutput](set-handler-output.md) задают объекты напрямую. Такой объект важнее функций из [initialize](initialize.md). Обработчик вызывает функцию, только если объекта еще нет.

### Типы записей журнала {#log-types}

Метод `write` получает вторым аргументом тип записи — константу [ExceptionHandlerLog](../exception-handler-log/index.md). Статические методы [ExceptionHandlerLog::logTypeToString](../exception-handler-log/log-type-to-string.md) и [ExceptionHandlerLog::logTypeToLevel](../exception-handler-log/log-type-to-level.md) возвращают имя типа и уровень PSR-3. Журнал `FileExceptionHandlerLog` выбирает по нему уровень сообщения логгера.

| Константа | Значение | Уровень | Кто передает |
| --- | --- | --- | --- |
| `UNCAUGHT_EXCEPTION` | `0` | `error` | [handleException](handle-exception.md) по умолчанию |
| `CAUGHT_EXCEPTION` | `1` | `error` | Код, который перехватил исключение и вызвал [writeToLog](write-to-log.md) с этим типом |
| `IGNORED_ERROR` | `2` | `error` | Обработчик не использует этот тип |
| `LOW_PRIORITY_ERROR` | `3` | `warning` | [handleError](handle-error.md) для ошибки, которая не выбрасывает исключение |
| `ASSERTION` | `4` | `critical` | [handleAssertion](handle-assertion.md), если проверка `assert` не выбрасывает исключение |
| `FATAL` | `5` | `critical` | [handleFatalError](handle-fatal-error.md) |

Для другого значения, в том числе для `null`, метод `logTypeToString` возвращает `UNKNOWN`, а `logTypeToLevel` — `info`.

## Как расширить обработчик {#extend}

Ядро создает объект `ExceptionHandler` напрямую, поэтому наследник класса не заменит обработчик приложения. Поведение ядра меняют через журнал ошибок и вывод сообщения.

Свой журнал — наследник [ExceptionHandlerLog](../exception-handler-log/index.md). Наследник реализует два абстрактных метода.

| Метод | Что делает |
| --- | --- |
| `initialize(array $options)` | Получает массив `settings` из ключа `log` секции `exception_handling` |
| `write($exception, $logType)` | Записывает исключение. Тип записи — константа из таблицы [Типы записей журнала](#log-types) |

Класс журнала подключают в ключе `log`. Ключ `class_name` задает имя класса, `required_file` — файл с классом. Подробнее — в разделе [Настройка логирования](../../../../framework/settings.md#exception-log). Пример класса журнала — `DemoMemoryLog` из примера выше.

Свой обработчик-наследник пригодится, только если код создает обработчик сам. Наследник может переопределить защищенные методы.

| Метод | Что делает в базовом классе |
| --- | --- |
| `initializeEnvironment()` | Метод [initialize](initialize.md) вызывает его первым. В режиме отладки метод задает `error_reporting` по типам из [setHandledErrorsTypes](set-handled-errors-types.md) и включает `display_errors`, `display_startup_errors` и `report_memleaks`. Без режима отладки оставляет в `error_reporting` только типы `E_ERROR` и `E_PARSE` |
| `getHandlerOutput()` | Возвращает объект вывода сообщения. Если объекта нет, вызывает функцию из `initialize` и запоминает результат |
| `getHandlerLog()` | Возвращает журнал ошибок или `null`. Если журнала нет, вызывает функцию из `initialize` и запоминает результат |

## Смотрите также

- [Application::getExceptionHandler](../../application/get-exception-handler.md)
- [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md)
- [Конфигурация ядра](../../../../framework/settings.md#exception-handling)
- [Как найти причину ошибки](../../../../framework/script-error.md)
- [Logger](../logger/index.md)
