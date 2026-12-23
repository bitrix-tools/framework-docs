---
title: IExceptionHandlerOutput — интерфейс вывода сообщения об ошибке
description: "Интерфейс Bitrix\\Main\\Diag\\IExceptionHandlerOutput описывает объект, который показывает сообщение о необработанном исключении. Обработчик исключений передает ему ошибку и режим отладки."
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `IExceptionHandlerOutput` реализует объект, который показывает сообщение о необработанном исключении. Обработчик [ExceptionHandler](../exception-handler/index.md) сам не формирует текст ошибки: он передает исключение объекту вывода.

Свой класс вывода пишут, когда нужно изменить вид страницы ошибки: показывать сообщение на своем шаблоне или отдавать JSON вместо HTML. Готовый объект передают в [ExceptionHandler::setHandlerOutput](../exception-handler/set-handler-output.md).

В ядре интерфейс реализуют два класса: один для консоли и обычного вывода, второй для HTTP-ответа. Какой класс выбрать, решает приложение.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [renderExceptionMessage](render-exception-message.md) | Показывает сообщение о необработанном исключении | |

## Реализации

В модуле `main` интерфейс реализуют классы:

| Класс | Описание |
| --- | --- |
| `Bitrix\Main\Diag\ExceptionHandlerOutput` | В режиме отладки выводит текст исключения и стек вызовов, без режима отладки — короткое сообщение об ошибке |
| `Bitrix\Main\Diag\HttpExceptionHandlerOutput` | Отправляет код ответа 500. В режиме отладки выводит текст исключения в теге `<pre>`, без режима отладки подключает файл `/error.php` из корня сайта |

## Смотрите также

- [renderExceptionMessage](render-exception-message.md)
- [ExceptionHandler::setHandlerOutput](../exception-handler/set-handler-output.md)
- [Application::createExceptionHandlerOutput](../../application/create-exception-handler-output.md)
- [ExceptionHandler::setDebugMode](../exception-handler/set-debug-mode.md)
