---
title: Записать исключение ExceptionHandlerLog::write
description: Абстрактный метод ExceptionHandlerLog::write записывает исключение или ошибку в журнал. Наследник сам решает, куда и в каком виде сохранить запись.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Абстрактный метод `ExceptionHandlerLog::write` записывает исключение или ошибку в журнал. Куда и в каком виде сохранить запись, решает наследник.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandlerLog`:

```php
abstract public function write($exception, $logType);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| exception\* | `\Throwable` | Задает исключение или ошибку, которую нужно записать. В базовом классе тип описан только в докблоке реализации `FileExceptionHandlerLog` |
| logType\* | `int` | Задает тип записи — одну из констант класса из раздела [Константы типов записей](index.md#log-types) |

Сигнатура PHP не объявляет типы `exception` и `logType`.

## Возвращаемое значение

Метод ничего не возвращает. Тип возврата в базовом классе не объявлен.

## Особенности

- Метод абстрактный: базовый класс не задает ни формат, ни место записи.
- Метод вызывается из обработчика, когда тот получает ошибку или исключение. Тип записи обработчик передает по ситуации, например `UNCAUGHT_EXCEPTION` или `FATAL`.
- Готовая реализация `FileExceptionHandlerLog` форматирует исключение, выбирает уровень логгера методом [logTypeToLevel](log-type-to-level.md) и пишет через [FileLogger](../file-logger/index.md).

## Примеры

**Пример.** Наследник `DemoMemoryLog` складывает записи в массив. Код записывает одно исключение и выводит журнал:

```php
<?php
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
$log->write(new \RuntimeException('Unit kg not found'), ExceptionHandlerLog::CAUGHT_EXCEPTION);

echo implode("\n", $log->records);
```

Код выведет `CAUGHT_EXCEPTION: Unit kg not found`.

## Смотрите также

- [ExceptionHandlerLog::initialize](initialize.md)
- [ExceptionHandlerLog::logTypeToLevel](log-type-to-level.md)
- [ExceptionHandler::setHandlerLog](../exception-handler/set-handler-log.md)
