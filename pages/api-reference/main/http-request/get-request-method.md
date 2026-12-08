---
title: Получить HTTP-метод запроса HttpRequest::getRequestMethod
description: Метод HttpRequest::getRequestMethod возвращает HTTP-метод запроса — GET, POST, PUT, DELETE и другие — или null при запуске из консоли.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getRequestMethod` возвращает HTTP-метод запроса, например `GET` или `POST`. Метод читает переменную сервера `REQUEST_METHOD` через `Server::getRequestMethod`.

Аналог в классическом API — элемент массива `$_SERVER['REQUEST_METHOD']`. В коде на D7 читайте метод запроса через объект запроса, а не через `$_SERVER`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getRequestMethod()
```

## Возвращаемое значение

Метод возвращает строку с HTTP-методом так, как ее передал веб-сервер, без изменения регистра, например `GET`, `POST`, `PUT` или `DELETE`.

Если переменной `REQUEST_METHOD` нет, например при запуске скрипта из консоли, метод возвращает `null`.

## Особенности

Для проверки метода POST есть отдельный метод [isPost](is-post.md). Другие методы сравнивайте со строкой, например `$request->getRequestMethod() === 'DELETE'`.

## Примеры

**Пример.** Код выбирает действие по HTTP-методу текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$method = Context::getCurrent()->getRequest()->getRequestMethod();

switch ($method)
{
    case 'GET':
        echo 'Show units';
        break;
    case 'POST':
        echo 'Save unit';
        break;
    case 'DELETE':
        echo 'Delete unit';
        break;
    case null:
        echo 'Console run';
        break;
    default:
        echo 'Method not allowed';
}
```

Для запроса методом `POST` код выведет `Save unit`. При запуске из консоли код выведет `Console run`.

Если установлены модули `dav` и `disk`, модуль `dav` перехватывает запросы методами WebDAV, в том числе `PUT` и `DELETE`, на событии `OnBeforeProlog`. Скрипт страницы такие запросы не получает. Перехват отключает константа `STOP_WEBDAV` со значением `true`, заданная до подключения пролога. Запросы по маршруту, у которого заданы HTTP-методы, модуль `dav` не перехватывает.

**Пример.** Код создает запрос с методом `PUT` и читает метод:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'PUT']), [], [], [], []);

var_dump($request->getRequestMethod(), $request->isPost());
```

Код выведет `string(3) "PUT" bool(false)`.

## Смотрите также

- [HttpRequest::isPost](is-post.md)
- [Request::isAjaxRequest](../request/is-ajax-request.md)
- [Запрос и ответ](../../../framework/request-response.md)
