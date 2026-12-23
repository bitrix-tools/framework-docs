---
title: ExceptionHandlerLog — основа журнала обработчика исключений
description: "Абстрактный класс Bitrix\\Main\\Diag\\ExceptionHandlerLog описывает журнал, в который обработчик исключений пишет ошибки. Наследник решает, куда и как записывать, а класс задает типы записей и их уровни PSR-3."
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ExceptionHandlerLog` — основа журнала ошибок для обработчика [ExceptionHandler](../exception-handler/index.md). Обработчик сам не пишет в файл: он передает исключение и тип записи объекту журнала.

Наследник пишут, когда ошибки нужно складывать не в файл, а в другое место: в свою таблицу, в систему сбора логов, в память для теста. Наследник реализует два абстрактных метода — [initialize](initialize.md) и [write](write.md). Готовый объект передают в [ExceptionHandler::setHandlerLog](../exception-handler/set-handler-log.md) или задают ключом `log` в секции `exception_handling` файла `.settings.php`.

Готовый журнал ядра — `Bitrix\Main\Diag\FileExceptionHandlerLog`. Он пишет в файл через логгер [FileLogger](../file-logger/index.md).

## Константы типов записей {#log-types}

Тип записи — константа класса. Обработчик передает его вторым аргументом в [write](write.md). Статические методы [logTypeToString](log-type-to-string.md) и [logTypeToLevel](log-type-to-level.md) возвращают имя типа и уровень PSR-3.

| Константа | Значение | Уровень PSR-3 | Кто передает |
| --- | --- | --- | --- |
| `UNCAUGHT_EXCEPTION` | `0` | `error` | [ExceptionHandler::handleException](../exception-handler/handle-exception.md) по умолчанию |
| `CAUGHT_EXCEPTION` | `1` | `error` | Код, который перехватил исключение и пишет его в журнал |
| `IGNORED_ERROR` | `2` | `error` | Обработчик не использует этот тип |
| `LOW_PRIORITY_ERROR` | `3` | `warning` | [ExceptionHandler::handleError](../exception-handler/handle-error.md), если ошибка не выбрасывает исключение |
| `ASSERTION` | `4` | `critical` | [ExceptionHandler::handleAssertion](../exception-handler/handle-assertion.md), если проверка `assert` не выбрасывает исключение |
| `FATAL` | `5` | `critical` | [ExceptionHandler::handleFatalError](../exception-handler/handle-fatal-error.md) |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [logTypeToString](log-type-to-string.md) | Возвращает имя типа записи журнала | |
| [logTypeToLevel](log-type-to-level.md) | Возвращает уровень PSR-3 для типа записи | |
| [write](write.md) | Записывает исключение в журнал | |
| [initialize](initialize.md) | Настраивает журнал по параметрам из конфигурации | |

Методы [write](write.md) и [initialize](initialize.md) абстрактные: их реализует наследник.

## Реализации

В модуле `main` класс наследует `Bitrix\Main\Diag\FileExceptionHandlerLog`. Он пишет записи в файл через [FileLogger](../file-logger/index.md), а уровень сообщения выбирает по типу записи методом [logTypeToLevel](log-type-to-level.md).

## Смотрите также

- [ExceptionHandler](../exception-handler/index.md)
- [ExceptionHandler::setHandlerLog](../exception-handler/set-handler-log.md)
- [Application::createExceptionHandlerLog](../../application/create-exception-handler-log.md)
- [Настройка логирования](../../../../framework/settings.md#exception-log)
