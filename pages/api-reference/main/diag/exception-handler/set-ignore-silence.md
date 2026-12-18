---
title: Обрабатывать ошибки под оператором @ ExceptionHandler::setIgnoreSilence
description: Метод ExceptionHandler::setIgnoreSilence задает, обрабатывает ли обработчик ошибки в выражениях с оператором подавления ошибок @.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setIgnoreSilence` задает, обрабатывает ли метод [handleError](handle-error.md) ошибки в выражениях с оператором `@`. Ядро вызывает метод со значением параметра `ignore_silence` секции `exception_handling` файла `.settings.php`, если это логическое значение.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setIgnoreSilence($ignoreSilence)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreSilence\* | `bool` | Задает, обрабатывать ли ошибки под оператором `@`. Если `true`, обработчик обрабатывает их как обычные ошибки. Если `false`, пропускает их. По умолчанию — `false` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Обработчик узнает оператор `@` по значению `error_reporting()`. Обработчик считает ошибку подавленной, если значение равно `0` или ровно маске `E_ERROR | E_PARSE | E_CORE_ERROR | E_COMPILE_ERROR | E_USER_ERROR | E_RECOVERABLE_ERROR`. В PHP 8 оператор `@` оставляет в `error_reporting` только эти типы из тех, что были включены. Например, при `error_reporting(E_ALL)` под оператором `@` функция `error_reporting()` возвращает `4437` — ровно эту маску.

Поэтому обработчик узнает оператор `@`, только если до него в `error_reporting` были включены все шесть типов. Если включены не все, обработчик не отличает ошибку под оператором `@` от обычной и обрабатывает ее при любом значении параметра.

На сайте ядро задает значение `error_reporting` в файле `bitrix/modules/main/include.php` после вызова [initialize](initialize.md) — по настройке «Режим вывода ошибок (error_reporting)» модуля `main`, без `E_DEPRECATED`, `E_WARNING` и `E_NOTICE`. От настройки зависит, узнает ли обработчик приложения оператор `@`.

| Значение настройки | `error_reporting()` под `@` | Что делает обработчик |
| --- | --- | --- |
| «Только ошибки», по умолчанию | `85` — без `E_USER_ERROR` и `E_RECOVERABLE_ERROR` | Не узнает оператор `@` и обрабатывает ошибку как обычную |
| «Ошибки и предупреждения» | `4437` | Узнает оператор `@` |
| «Не выводить» | `0` | Считает подавленными все ошибки, даже без `@`, и при значении `false` пропускает их все |

## Примеры

**Пример.** Код временно включает все типы ошибок в `error_reporting` и передает отдельному обработчику две ошибки под оператором `@` — до и после вызова `setIgnoreSilence(true)`. Блок `finally` возвращает прежнее значение `error_reporting`:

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
$errorReporting = error_reporting(E_ALL);

try
{
    @$handler->handleError(E_USER_WARNING, 'Unit cache is stale', $file, 12);

    $handler->setIgnoreSilence(true);
    @$handler->handleError(E_USER_WARNING, 'Unit g is not used', $file, 14);
}
finally
{
    error_reporting($errorReporting);
}

echo implode("\n", $log->records);
```

Код выведет `LOW_PRIORITY_ERROR: Unit g is not used`.

Первую ошибку обработчик пропустил, вторую — записал в журнал.

## Смотрите также

- [ExceptionHandler::handleError](handle-error.md)
- [Конфигурация ядра](../../../../framework/settings.md#exception-handling)
