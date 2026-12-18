---
title: Включить режим отладки ExceptionHandler::setDebugMode
description: Метод ExceptionHandler::setDebugMode включает или выключает режим отладки обработчика ошибок. В режиме отладки сообщение об ошибке содержит текст исключения и стек вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setDebugMode` включает или выключает режим отладки. Ядро вызывает метод со значением параметра `debug` секции `exception_handling` файла `.settings.php`.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setDebugMode($debug)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| debug\* | `bool` | Включает режим отладки, если равен `true`. По умолчанию режим выключен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Режим отладки влияет на работу двух методов.

- Метод [initialize](initialize.md) настраивает PHP. В режиме отладки он задает `error_reporting` по типам из [setHandledErrorsTypes](set-handled-errors-types.md), включает `display_errors`, `display_startup_errors`, `report_memleaks` и проверки `assert` с вызовом [handleAssertion](handle-assertion.md). Без режима отладки он оставляет в `error_reporting` только типы `E_ERROR` и `E_PARSE` и выключает проверки `assert`. На сайте ядро после `initialize` задает `error_reporting` заново в файле `bitrix/modules/main/include.php` — по настройке «Режим вывода ошибок (error_reporting)» модуля `main`.
- Метод [handleException](handle-exception.md) передает признак режима в метод `renderExceptionMessage` объекта вывода. Класс ядра `ExceptionHandlerOutput` в режиме отладки выводит текст исключения и стек вызовов, иначе — короткое сообщение без подробностей.

Вызывайте метод до [initialize](initialize.md). После вызова `initialize` метод меняет только сообщение об ошибке. Настройки PHP остаются прежними.

Не включайте режим отладки на рабочем сайте. Посетители увидят стек вызовов и пути к файлам.

## Примеры

**Пример.** Код включает режим отладки у отдельного обработчика и передает ему исключение. Объект вывода `DemoOutput` показывает, в каком режиме обработчик вызвал его:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;
use Bitrix\Main\Diag\IExceptionHandlerOutput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoOutput implements IExceptionHandlerOutput
{
    public function renderExceptionMessage($exception, $debug = false)
    {
        echo ($debug ? 'Debug: ' : 'Error: ') . $exception->getMessage() . "\n";
    }
}

$handler = new ExceptionHandler();
$handler->setDebugMode(true);
$handler->setHandlerOutput(new DemoOutput());

$handler->handleException(new \RuntimeException('Unit kg not found'));
```

Код выведет `Debug: Unit kg not found`.

Метод `handleException` завершает скрипт. Код после него не выполняется.

## Смотрите также

- [ExceptionHandler::handleException](handle-exception.md)
- [ExceptionHandler::initialize](initialize.md)
- [Конфигурация ядра](../../../../framework/settings.md#exception-handling)
