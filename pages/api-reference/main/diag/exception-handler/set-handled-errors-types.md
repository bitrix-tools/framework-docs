---
title: Задать перехватываемые типы ошибок ExceptionHandler::setHandledErrorsTypes
description: Метод ExceptionHandler::setHandledErrorsTypes задает битовую маску типов ошибок PHP, которые перехватывает обработчик. Остальные ошибки обрабатывает PHP.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setHandledErrorsTypes` задает типы ошибок PHP, которые перехватывает обработчик. Ядро вызывает метод со значением параметра `handled_errors_types` секции `exception_handling` файла `.settings.php`, если это целое число.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setHandledErrorsTypes($handledErrorsTypes)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| handledErrorsTypes\* | `int` | Задает битовую маску из констант `E_*`, например `E_ALL & ~E_NOTICE`. По умолчанию — `E_ERROR`, `E_PARSE`, `E_CORE_ERROR`, `E_COMPILE_ERROR`, `E_USER_ERROR` и `E_RECOVERABLE_ERROR` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Маску используют два метода.

- [initialize](initialize.md) регистрирует [handleError](handle-error.md) только для типов из маски. Ошибки других типов обрабатывает PHP. В режиме отладки `initialize` также задает маску в `error_reporting`.
- [handleFatalError](handle-fatal-error.md) обрабатывает фатальную ошибку, только если ее тип входит в маску.

Метод [handleError](handle-error.md) сам не проверяет маску. Метод [setExceptionErrorsTypes](set-exception-errors-types.md) задает, для каких из полученных ошибок обработчик выбрасывает исключение. Обработчик пишет остальные ошибки в журнал.

Задавайте маску до вызова `initialize`. Метод `initialize` передает ее в PHP один раз.

## Примеры

**Пример.** Код задает маску из всех типов, кроме `E_USER_DEPRECATED`, регистрирует отдельный обработчик с журналом в памяти и вызывает два сообщения — `E_USER_NOTICE` и `E_USER_DEPRECATED`. Блок `finally` возвращает обработчики ядра, `error_reporting` и настройку `assert`:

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
$handler->setHandledErrorsTypes(E_ALL & ~E_USER_DEPRECATED);
$handler->setHandlerLog($log);

$errorReporting = error_reporting();
$assertActive = assert_options(ASSERT_ACTIVE);

$handler->initialize(
    function ()
    {
        return new ExceptionHandlerOutput();
    }
);

try
{
    trigger_error('Unit g is not used', E_USER_NOTICE);
    trigger_error('Rate table is old', E_USER_DEPRECATED);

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

Код выведет `LOW_PRIORITY_ERROR: Unit g is not used`.

Тип `E_USER_DEPRECATED` не входит в маску, поэтому обработчик его не получил и не записал в журнал.

## Смотрите также

- [ExceptionHandler::setExceptionErrorsTypes](set-exception-errors-types.md)
- [ExceptionHandler::initialize](initialize.md)
- [Маски типов ошибок](../../../../framework/settings.md#error-masks)
