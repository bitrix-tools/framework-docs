---
title: Обработать ошибку PHP ExceptionHandler::handleError
description: Метод ExceptionHandler::handleError превращает ошибку PHP в исключение ErrorException. Для типов из маски исключений метод выбрасывает его, для остальных — пишет в журнал ошибок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::handleError` обрабатывает ошибку PHP. Он создает из нее исключение `\ErrorException` и выбрасывает его или пишет в журнал ошибок. Метод [initialize](initialize.md) регистрирует `handleError` функцией `set_error_handler` для типов из [setHandledErrorsTypes](set-handled-errors-types.md), и PHP вызывает его сам.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function handleError($code, $message, $file, $line)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `int` | Передает тип ошибки — константу `E_*` |
| message\* | `string` | Передает текст ошибки |
| file\* | `string` | Передает путь к файлу, в котором произошла ошибка |
| line\* | `int` | Передает номер строки |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если не выбросил исключение. Для PHP это значит, что ошибка обработана и стандартный обработчик PHP ее не покажет.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\ErrorException` | Тип ошибки входит в маску [setExceptionErrorsTypes](set-exception-errors-types.md). Ошибка не подавлена оператором `@` и файл относится к модулю из [setTrackModules](set-track-modules.md) или список модулей пуст |

## Особенности

Метод создает исключение `\ErrorException` с текстом ошибки, кодом `0`, типом ошибки в поле `severity`, файлом и строкой. Дальше метод проверяет условия по порядку.

1. Ошибка подавлена оператором `@` и [setIgnoreSilence](set-ignore-silence.md) не включен — метод возвращает `true` и ничего не делает. Подробнее о том, как обработчик узнает оператор `@`, — на странице [setIgnoreSilence](set-ignore-silence.md).
2. Файл не относится к модулям из [setTrackModules](set-track-modules.md) — метод возвращает `true` и ничего не делает.
3. Тип ошибки входит в маску [setExceptionErrorsTypes](set-exception-errors-types.md) — метод выбрасывает исключение.
4. В остальных случаях метод пишет исключение в журнал с типом `ExceptionHandlerLog::LOW_PRIORITY_ERROR` и возвращает `true`.

## Примеры

**Пример.** Код передает отдельному обработчику с журналом в памяти предупреждение и ошибку `E_USER_ERROR`:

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

$file = '/local/modules/vendor.units/lib/import.php';

var_dump($handler->handleError(E_USER_WARNING, 'Unit cache is stale', $file, 12));

try
{
    $handler->handleError(E_USER_ERROR, 'Unit kg not found', $file, 20);
}
catch (\ErrorException $exception)
{
    echo $exception->getMessage() . ', severity ' . $exception->getSeverity() . ', line ' . $exception->getLine() . "\n";
}

echo implode("\n", $log->records);
```

Код выведет:

```text
bool(true)
Unit kg not found, severity 256, line 20
LOW_PRIORITY_ERROR: Unit cache is stale
```

## Смотрите также

- [ExceptionHandler::setExceptionErrorsTypes](set-exception-errors-types.md)
- [ExceptionHandler::setHandledErrorsTypes](set-handled-errors-types.md)
- [ExceptionHandler::setTrackModules](set-track-modules.md)
