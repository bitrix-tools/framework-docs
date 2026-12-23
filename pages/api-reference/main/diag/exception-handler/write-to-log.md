---
title: Записать исключение в журнал ExceptionHandler::writeToLog
description: Метод ExceptionHandler::writeToLog пишет исключение в журнал ошибок. Без настроенного журнала метод ничего не делает. Используйте его, чтобы записать исключение, которое код перехватил сам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::writeToLog` пишет исключение в журнал ошибок. Используйте его у обработчика приложения, чтобы записать исключение, которое код перехватил сам. Например, так ядро пишет исключения фоновых задач. Пример с обработчиком приложения — на странице [Application::getExceptionHandler](../../application/get-exception-handler.md).

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function writeToLog($exception, $logType = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| exception\* | `\Throwable` | Передает исключение или ошибку `\Error` |
| logType | `int` или `null` | Задает тип записи — константу [ExceptionHandlerLog](../exception-handler-log/index.md), например `ExceptionHandlerLog::CAUGHT_EXCEPTION`. По умолчанию — `null`. Список типов — в разделе [Типы записей журнала](index.md#log-types) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод получает журнал из [setHandlerLog](set-handler-log.md) или функции из [initialize](initialize.md) и вызывает его метод `write`. Если журнала нет, метод ничего не делает и не сообщает об этом. У обработчика приложения журнал есть, только если в секции `exception_handling` файла `.settings.php` настроен ключ `log`. Подробнее — в разделе [Настройка логирования](../../../../framework/settings.md#exception-log).

Без `logType` журнал ядра `FileExceptionHandlerLog` пишет запись с типом `UNKNOWN` и уровнем `info`. Чтобы запись было проще найти, передавайте `ExceptionHandlerLog::CAUGHT_EXCEPTION`. Тогда запись получит тип `CAUGHT_EXCEPTION` и уровень `error`.

## Примеры

**Пример.** Код пишет два исключения в журнал в памяти отдельного обработчика — с типом и без. Журнал в примере не меняет файлы сайта:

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
        $level = static::logTypeToLevel($logType);
        $this->records[] = static::logTypeToString($logType) . ' (' . $level . '): ' . $exception->getMessage();
    }
}

$log = new DemoMemoryLog();
$handler = new ExceptionHandler();
$handler->setHandlerLog($log);

$handler->writeToLog(new \RuntimeException('Unit kg not found'), ExceptionHandlerLog::CAUGHT_EXCEPTION);
$handler->writeToLog(new \RuntimeException('Rate is invalid'));

echo implode("\n", $log->records);
```

Код выведет:

```text
CAUGHT_EXCEPTION (error): Unit kg not found
UNKNOWN (info): Rate is invalid
```

## Смотрите также

- [Application::getExceptionHandler](../../application/get-exception-handler.md)
- [ExceptionHandler::setHandlerLog](set-handler-log.md)
- [Настройка логирования](../../../../framework/settings.md#exception-log)
