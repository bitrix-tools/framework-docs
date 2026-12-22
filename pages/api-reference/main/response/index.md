---
title: Response — базовый класс ответа
description: Абстрактный класс Bitrix\Main\Response хранит тело ответа и отправляет его клиенту. Статус, заголовки и cookie добавляет наследник HttpResponse.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Response` — общий предок объектов ответа. Он хранит тело ответа и отправляет его клиенту. Статус, заголовки и cookie добавляет наследник [HttpResponse](../http-response/index.md).

Ответ текущего запроса возвращает метод [Context::getResponse](../context/get-response.md). В HTTP-запросе и при запуске из консоли это объект `HttpResponse`. Методы [Context::initialize](../context/initialize.md), [Context::setResponse](../context/set-response.md) и [Application::end](../application/end.md) принимают любой ответ — они объявляют параметр с типом `Response`.

Класс абстрактный — создать объект `Response` нельзя. Конструктор класса публичный, но пустой. Конструктор наследника создает объект, например `new HttpResponse()`, поэтому у конструктора `Response` нет своей страницы.

Подробнее — в разделе «Ответ» статьи [Запрос и ответ](../../../framework/request-response.md#response).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [setContent](set-content.md) | Задает тело ответа | |
| [appendContent](append-content.md) | Добавляет текст в конец тела ответа | |
| [getContent](get-content.md) | Возвращает тело ответа | |
| [send](send.md) | Отправляет тело ответа | |
| [flush](flush.md) | Выводит переданный текст | |
| [clear](clear.md) | Ничего не делает в базовом классе. Наследник может переопределить метод | |

## Наследники {#implementations}

| Класс | Назначение |
| --- | --- |
| [HttpResponse](../http-response/index.md) | HTTP-ответ со статусом, заголовками и cookie. Переопределяет конструктор и метод [flush](flush.md) |

Классы ответов из пространства имен `Bitrix\Main\Engine\Response`, например [Json](../engine/response/json/index.md) и [Redirect](../engine/response/redirect/index.md), наследуют `HttpResponse`. Список — на странице [HttpResponse](../http-response/index.md).

## Свой класс ответа {#extend}

У класса нет абстрактных методов, поэтому наследнику не обязательно что-то реализовывать. Наследник может переопределить публичные методы и два защищенных метода.

| Метод | Что делает в базовом классе | Кто вызывает |
| --- | --- | --- |
| `writeBody($text)` | Выводит текст через `echo` | Метод [flush](flush.md) базового класса и `HttpResponse::flush` |
| `checkContent($content)` | Возвращает `true` для строки, числа, `null` и объекта с методом `__toString` | Методы [setContent](set-content.md) и [appendContent](append-content.md). Если метод вернул `false`, они выбрасывают `Bitrix\Main\ArgumentTypeException` |
| [flush](flush.md) | Передает текст в `writeBody` | Метод [send](send.md) |
| [send](send.md) | Передает тело ответа в `flush` | Метод [Application::end](../application/end.md) |
| [clear](clear.md) | Ничего не делает | |

Чтобы изменить способ вывода тела и сохранить остальную логику, переопределяйте `writeBody`, а не `flush`. Например, так делает класс `ConsoleResponse` из примера ниже.

## Примеры

**Пример.** Класс `ConsoleResponse` наследует `Response` и добавляет перевод строки после тела ответа. Код задает тело и отправляет ответ:

```php
<?php
use Bitrix\Main\Response;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class ConsoleResponse extends Response
{
    protected function writeBody($text)
    {
        echo $text . PHP_EOL;
    }
}

$response = new ConsoleResponse();
$response->setContent('Unit: kg');
$response->send();

echo 'done';
```

Код выведет:

```text
Unit: kg
done
```

## Смотрите также

- [HttpResponse](../http-response/index.md)
- [Context::getResponse](../context/get-response.md)
- [Application::end](../application/end.md)
- [Запрос и ответ](../../../framework/request-response.md)
