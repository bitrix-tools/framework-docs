---
title: Показать сообщение об ошибке IExceptionHandlerOutput::renderExceptionMessage
description: Метод IExceptionHandlerOutput::renderExceptionMessage выводит сообщение о необработанном исключении. Режим отладки решает, показывать ли текст исключения и стек вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IExceptionHandlerOutput::renderExceptionMessage` выводит сообщение о необработанном исключении. Что именно показать, решает режим отладки: подробный текст исключения или короткое сообщение об ошибке.

Сигнатура метода в интерфейсе `Bitrix\Main\Diag\IExceptionHandlerOutput`:

```php
public function renderExceptionMessage($exception, $debug = false);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| exception\* | `\Error` или `\Exception` | Задает исключение или ошибку, сообщение о которой нужно показать |
| debug | `bool` | Включает подробный вывод: текст исключения и стек вызовов. По умолчанию — `false` |

Сигнатура PHP не объявляет типы `exception` и `debug`. Тип `exception` в таблице — из докблока.

## Возвращаемое значение

Метод ничего не возвращает: он выводит сообщение сразу. Тип возврата интерфейс не объявляет, поэтому реализация сама решает, что делать с результатом.

## Особенности

- Метод вызывается из [ExceptionHandler::handleException](../exception-handler/handle-exception.md). Обработчик передает режим отладки, который задали методом [setDebugMode](../exception-handler/set-debug-mode.md).
- Реализация `HttpExceptionHandlerOutput` перед выводом отправляет код ответа 500 и заголовки.

## Примеры

**Пример.** Класс `DemoOutput` реализует интерфейс. При включенном режиме отладки он выводит класс и текст исключения, иначе — короткое сообщение:

```php
<?php
use Bitrix\Main\Diag\IExceptionHandlerOutput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoOutput implements IExceptionHandlerOutput
{
    public function renderExceptionMessage($exception, $debug = false)
    {
        if ($debug)
        {
            echo get_class($exception) . ': ' . $exception->getMessage();
        }
        else
        {
            echo 'При выполнении скрипта возникла ошибка';
        }
    }
}

$output = new DemoOutput();
$exception = new \RuntimeException('Unit kg not found');

$output->renderExceptionMessage($exception, true);
echo "\n";
$output->renderExceptionMessage($exception, false);
```

Код выведет:

```text
RuntimeException: Unit kg not found
При выполнении скрипта возникла ошибка
```

## Смотрите также

- [IExceptionHandlerOutput](index.md)
- [ExceptionHandler::setHandlerOutput](../exception-handler/set-handler-output.md)
- [ExceptionHandler::setDebugMode](../exception-handler/set-debug-mode.md)
