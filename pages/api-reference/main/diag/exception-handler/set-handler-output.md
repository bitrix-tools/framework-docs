---
title: Задать вывод сообщения об ошибке ExceptionHandler::setHandlerOutput
description: Метод ExceptionHandler::setHandlerOutput задает объект с интерфейсом IExceptionHandlerOutput, который показывает сообщение о необработанном исключении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setHandlerOutput` задает объект, который показывает сообщение об ошибке. Метод [handleException](handle-exception.md) передает этому объекту исключение, которое никто не перехватил.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setHandlerOutput(IExceptionHandlerOutput $handlerOutput)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| handlerOutput\* | [`Bitrix\Main\Diag\IExceptionHandlerOutput`](../i-exception-handler-output/index.md) | Задает объект вывода. Интерфейс требует один метод — `renderExceptionMessage($exception, $debug = false)` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Объект из этого метода важнее функции из [initialize](initialize.md). Обработчик вызывает функцию, только если объекта нет.

Метод `renderExceptionMessage` получает исключение и признак режима отладки из [setDebugMode](set-debug-mode.md). В ядре интерфейс реализуют два класса.

| Класс | Режим отладки | Без режима отладки |
| --- | --- | --- |
| `Bitrix\Main\Diag\ExceptionHandlerOutput` | Выводит текст исключения и стек вызовов | Выводит сообщение «При выполнении скрипта возникла ошибка» со ссылкой на настройки `.settings.php` |
| `Bitrix\Main\Diag\HttpExceptionHandlerOutput` | Отправляет код ответа 500 и выводит текст исключения и стек вызовов в теге `<pre>` | Отправляет код ответа 500 и подключает файл `/error.php` из корня сайта. Если файла нет, выводит то же сообщение, что `ExceptionHandlerOutput` |

## Примеры

**Пример.** Код задает отдельному обработчику объект вывода `DemoOutput` и передает обработчику исключение:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\IExceptionHandlerOutput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoOutput implements IExceptionHandlerOutput
{
    public function renderExceptionMessage($exception, $debug = false)
    {
        echo 'Import failed: ' . $exception->getMessage() . "\n";
    }
}

$handler = new ExceptionHandler();
$handler->setHandlerOutput(new DemoOutput());

$handler->handleException(new \RuntimeException('Unit kg not found'));
```

Код выведет `Import failed: Unit kg not found`.

Метод `handleException` завершает скрипт. Код после него не выполняется.

## Смотрите также

- [ExceptionHandler::handleException](handle-exception.md)
- [Application::createExceptionHandlerOutput](../../application/create-exception-handler-output.md)
- [Своя страница ошибки](../../../../framework/settings.md#error-page)
