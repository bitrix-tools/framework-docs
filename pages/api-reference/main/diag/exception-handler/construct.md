---
title: Создать обработчик ошибок ExceptionHandler::__construct
description: Конструктор ExceptionHandler создает обработчик ошибок и исключений с параметрами по умолчанию — обработчик перехватывает только фатальные типы ошибок и выбрасывает для них исключение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ExceptionHandler::__construct` создает обработчик ошибок и исключений с параметрами по умолчанию. Ядро само создает обработчик приложения. Получите его методом [Application::getExceptionHandler](../../application/get-exception-handler.md). Конструктор нужен, если код обрабатывает ошибки отдельно от приложения, например в своем скрипте или в тесте.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function __construct()
```

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Конструктор задает типы ошибок, которые обработчик перехватывает и для которых выбрасывает исключение: `E_ERROR`, `E_PARSE`, `E_CORE_ERROR`, `E_COMPILE_ERROR`, `E_USER_ERROR` и `E_RECOVERABLE_ERROR`. Остальные параметры получают значения при объявлении свойств.

| Параметр | Значение по умолчанию | Метод |
| --- | --- | --- |
| Режим отладки | Выключен | [setDebugMode](set-debug-mode.md) |
| Резерв памяти | Выключен | [setOverflowMemoryCatching](set-overflow-memory-catching.md) |
| Модули, в файлах которых обработчик отслеживает ошибки | Пустой массив — все файлы | [setTrackModules](set-track-modules.md) |
| Обработка ошибок под оператором `@` | Выключена | [setIgnoreSilence](set-ignore-silence.md) |
| Исключение при неудачной проверке `assert` | Включено | [setAssertionThrowsException](set-assertion-throws-exception.md) |
| Тип ошибки для проверки `assert` | `E_USER_ERROR` | [setAssertionErrorType](set-assertion-error-type.md) |
| Журнал ошибок и вывод сообщения | Нет | [setHandlerLog](set-handler-log.md), [setHandlerOutput](set-handler-output.md) |

Новый объект не перехватывает ошибки PHP. Обработчик начинает работать после вызова [initialize](initialize.md).

## Примеры

**Пример.** Код создает обработчик с журналом в памяти. Обработчик записывает предупреждение в журнал, а для ошибки `E_USER_ERROR` выбрасывает исключение:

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

$handler->handleError(E_USER_WARNING, 'Unit cache is stale', '/local/php_interface/init.php', 12);

try
{
    $handler->handleError(E_USER_ERROR, 'Unit kg not found', '/local/php_interface/init.php', 20);
}
catch (\ErrorException $exception)
{
    echo get_class($exception) . ': ' . $exception->getMessage() . "\n";
}

echo implode("\n", $log->records);
```

Код выведет:

```text
ErrorException: Unit kg not found
LOW_PRIORITY_ERROR: Unit cache is stale
```

## Смотрите также

- [ExceptionHandler::initialize](initialize.md)
- [Application::getExceptionHandler](../../application/get-exception-handler.md)
