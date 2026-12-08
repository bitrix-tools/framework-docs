---
title: Получить выбор пользователя о постоянных cookie HttpRequest::getCookiesMode
description: Метод HttpRequest::getCookiesMode возвращает значение cookie STORE_COOKIES — Y, N или null, если пользователь еще не выбрал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getCookiesMode` возвращает выбор пользователя о постоянных cookie. Выбор хранит cookie сайта `STORE_COOKIES`, ее задает метод [HttpResponse::allowPersistentCookies](../http-response/allow-persistent-cookies.md).

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getCookiesMode()
```

## Возвращаемое значение

| Значение | Когда метод возвращает |
| --- | --- |
| `'Y'` | Пользователь разрешил постоянные cookie |
| `'N'` | Пользователь запретил постоянные cookie |
| `null` | Cookie `STORE_COOKIES` в запросе нет, пользователь еще не выбрал |

## Особенности

Метод [HttpResponse::addCookie](../http-response/add-cookie.md) учитывает выбор, если параметр `ask_to_store_cookies` модуля `main` равен `Y`. Пока метод `getCookiesMode` не возвращает `'Y'`, `addCookie` превращает постоянные cookie в cookie сессии.

## Примеры

**Пример.** Код создает запрос с cookie `STORE_COOKIES` и читает выбор:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server([]), [], [], [], ['BITRIX_SM_STORE_COOKIES' => 'Y']);
$emptyRequest = new HttpRequest(new Server([]), [], [], [], []);

var_dump($request->getCookiesMode(), $emptyRequest->getCookiesMode());
```

Если параметр `cookie_name` модуля `main` не меняли, код выведет `string(1) "Y" NULL`.

## Смотрите также

- [HttpResponse::allowPersistentCookies](../http-response/allow-persistent-cookies.md)
- [HttpRequest::getCookie](get-cookie.md)
