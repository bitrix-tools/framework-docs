---
title: Задать журнал ошибок ExceptionHandler::setHandlerLog
description: Метод ExceptionHandler::setHandlerLog задает объект журнала ошибок — наследника ExceptionHandlerLog, в который обработчик пишет исключения и ошибки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setHandlerLog` задает журнал ошибок. Обработчик пишет в журнал исключения и ошибки через метод [writeToLog](write-to-log.md).

Журнал обработчика приложения настраивают в ключе `log` секции `exception_handling` файла `.settings.php`, а не этим методом. Подробнее — в разделе [Настройка логирования](../../../../framework/settings.md#exception-log).

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setHandlerLog(?ExceptionHandlerLog $handlerLog = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| handlerLog | `Bitrix\Main\Diag\ExceptionHandlerLog` или `null` | Задает журнал ошибок — объект наследника [ExceptionHandlerLog](../exception-handler-log/index.md). По умолчанию — `null` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Журнал из этого метода важнее функции из [initialize](initialize.md). Обработчик вызывает функцию, только если журнала нет.

Значение `null` сбрасывает журнал. Если обработчику передали функцию в метод [initialize](initialize.md), при следующей записи он вызовет ее и создаст журнал заново. Без функции обработчик перестанет писать в журнал.

Наследник `ExceptionHandlerLog` реализует методы `write` и `initialize`. Подробнее — в разделе [Как расширить обработчик](index.md#extend).

## Примеры

**Пример.** Код задает отдельному обработчику журнал во временном файле через класс ядра `FileExceptionHandlerLog` и пишет в него исключение. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\ExceptionHandlerLog;
use Bitrix\Main\Diag\FileExceptionHandlerLog;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_errors.log';

try
{
    $log = new FileExceptionHandlerLog();
    $log->initialize(['file' => $file]);

    $handler = new ExceptionHandler();
    $handler->setHandlerLog($log);
    $handler->writeToLog(new \RuntimeException('Unit kg not found'), ExceptionHandlerLog::CAUGHT_EXCEPTION);

    $lines = file($file, FILE_IGNORE_NEW_LINES);
    echo rtrim(preg_replace('/^.+ - Host: .*? - /', '', $lines[0])) . "\n" . $lines[1];
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет:

```text
CAUGHT_EXCEPTION - [RuntimeException]
Unit kg not found (0)
```

Код примера отрезал дату и хост в начале записи. Дальше идут тип записи, класс исключения, сообщение и код исключения. В следующих строках файла — файл и строка, где код создал исключение, стек вызовов и разделитель `----------`.

## Смотрите также

- [ExceptionHandler::writeToLog](write-to-log.md)
- [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md)
- [FileLogger](../file-logger/index.md)
