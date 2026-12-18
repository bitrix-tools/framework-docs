---
title: Задать типы ошибок для исключения ExceptionHandler::setExceptionErrorsTypes
description: Метод ExceptionHandler::setExceptionErrorsTypes задает битовую маску типов ошибок, для которых обработчик выбрасывает исключение ErrorException. Ошибки других типов обработчик пишет в журнал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setExceptionErrorsTypes` задает типы ошибок, для которых [handleError](handle-error.md) выбрасывает исключение `\ErrorException`. Ошибки других типов обработчик пишет в журнал ошибок. Ядро вызывает метод со значением параметра `exception_errors_types` секции `exception_handling` файла `.settings.php`, если это целое число.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setExceptionErrorsTypes($errorTypesException)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| errorTypesException\* | `int` | Задает битовую маску из констант `E_*`. По умолчанию — `E_ERROR`, `E_PARSE`, `E_CORE_ERROR`, `E_COMPILE_ERROR`, `E_USER_ERROR` и `E_RECOVERABLE_ERROR` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Обработчик получает только ошибки из маски [setHandledErrorsTypes](set-handled-errors-types.md). Если типа нет в той маске, обработчик не выбросит для него исключение, даже если тип есть в маске `setExceptionErrorsTypes`.

PHP выбрасывает исключение из метода [handleError](handle-error.md) в месте ошибки. Код может перехватить его блоком `try`/`catch`. Если исключение никто не перехватил, его получает метод [handleException](handle-exception.md).

## Примеры

**Пример.** Код добавляет `E_USER_WARNING` в маску отдельного обработчика и передает ему предупреждение и уведомление:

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
$handler->setExceptionErrorsTypes(E_USER_ERROR | E_USER_WARNING);

$file = '/local/modules/vendor.units/lib/import.php';

try
{
    $handler->handleError(E_USER_WARNING, 'Unit cache is stale', $file, 12);
}
catch (\ErrorException $exception)
{
    echo 'Exception: ' . $exception->getMessage() . "\n";
}

$handler->handleError(E_USER_NOTICE, 'Unit g is not used', $file, 14);

echo implode("\n", $log->records);
```

Код выведет:

```text
Exception: Unit cache is stale
LOW_PRIORITY_ERROR: Unit g is not used
```

## Смотрите также

- [ExceptionHandler::setHandledErrorsTypes](set-handled-errors-types.md)
- [ExceptionHandler::handleError](handle-error.md)
- [Маски типов ошибок](../../../../framework/settings.md#error-masks)
