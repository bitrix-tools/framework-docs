---
title: Проверить AJAX-запрос Request::isAjaxRequest
description: Метод Request::isAjaxRequest проверяет, пришел ли запрос через AJAX, по заголовкам BX-Ajax и X-Requested-With.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 15.5.0

{% endnote %}

Метод `Request::isAjaxRequest` проверяет, пришел ли запрос через AJAX. Метод читает заголовки запроса из данных сервера [getServer](get-server.md).

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function isAjaxRequest()
```

## Возвращаемое значение

Метод возвращает `true`, если выполняется хотя бы одно условие:

- в данных сервера есть ключ `HTTP_BX_AJAX` с любым значением, в том числе пустым,
- ключ `HTTP_X_REQUESTED_WITH` равен `XMLHttpRequest`.

Иначе метод возвращает `false`.

## Особенности

Метод сравнивает значение `HTTP_X_REQUESTED_WITH` с учетом регистра. Значение `xmlhttprequest` не делает запрос AJAX-запросом.

## Примеры

**Пример 1.** Код выводит, пришел ли текущий запрос через AJAX:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->isAjaxRequest() ? 'AJAX request' : 'Regular request';
```

Для запроса с заголовком `X-Requested-With: XMLHttpRequest` код выведет `AJAX request`. При открытии страницы в браузере и при запуске из консоли код выведет `Regular request`.

**Пример 2.** Код создает три запроса с разными заголовками и проверяет их:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$headerSets = [
    ['HTTP_BX_AJAX' => 'true'],
    ['HTTP_X_REQUESTED_WITH' => 'XMLHttpRequest'],
    ['HTTP_X_REQUESTED_WITH' => 'xmlhttprequest'],
];

foreach ($headerSets as $headers)
{
    $request = new HttpRequest(new Server($headers), [], [], [], []);
    var_dump($request->isAjaxRequest());
}
```

Код выведет `bool(true)`, `bool(true)` и `bool(false)`.

## Смотрите также

- [Request::isAdminSection](is-admin-section.md)
- [Request::getServer](get-server.md)
