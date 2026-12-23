---
title: Настроить журнал ExceptionHandlerLog::initialize
description: Абстрактный метод ExceptionHandlerLog::initialize получает параметры журнала из конфигурации ядра. Наследник сам решает, какие ключи массива использовать.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Абстрактный метод `ExceptionHandlerLog::initialize` настраивает журнал по параметрам из конфигурации ядра. Наследник сам решает, какие ключи массива использовать.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandlerLog`:

```php
abstract public function initialize(array $options);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| options\* | `array` | Задает параметры журнала из ключа `settings` секции `exception_handling`. Ядро передает пустой массив, если ключа нет |

## Возвращаемое значение

Метод ничего не возвращает. Тип возврата в базовом классе не объявлен.

## Особенности

- Метод вызывается из [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md) сразу после создания объекта журнала: с массивом `settings` или с пустым массивом.
- Метод абстрактный: набор ключей задает реализация. Например, `FileExceptionHandlerLog` читает ключи `file`, `log_size` и `level`.
- Если объект журнала задали напрямую методом [ExceptionHandler::setHandlerLog](../exception-handler/set-handler-log.md), ядро метод не вызывает. Вызовите его сами, если журналу нужны параметры.

## Примеры

**Пример.** Наследник `DemoOptionsLog` сохраняет полученные параметры. Код передает настройку и выводит ее:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandlerLog;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoOptionsLog extends ExceptionHandlerLog
{
    public array $options = [];

    public function initialize(array $options)
    {
        $this->options = $options;
    }

    public function write($exception, $logType)
    {
    }
}

$log = new DemoOptionsLog();
$log->initialize(['level' => 3]);

echo 'level=' . $log->options['level'];
```

Код выведет `level=3`.

## Смотрите также

- [ExceptionHandlerLog::write](write.md)
- [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md)
- [ExceptionHandler::setHandlerLog](../exception-handler/set-handler-log.md)
