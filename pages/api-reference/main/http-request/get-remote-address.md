---
title: Получить IP-адрес клиента HttpRequest::getRemoteAddress
description: Метод HttpRequest::getRemoteAddress возвращает IP-адрес клиента из переменной сервера REMOTE_ADDR.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getRemoteAddress` возвращает IP-адрес, с которого пришел запрос. Метод читает переменную сервера `REMOTE_ADDR`.

Аналог в классическом API — элемент массива `$_SERVER['REMOTE_ADDR']`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getRemoteAddress()
```

## Возвращаемое значение

Метод возвращает IP-адрес строкой. Если переменной `REMOTE_ADDR` нет, например при запуске из консоли, метод возвращает `null`.

## Особенности

Метод не читает заголовки `X-Forwarded-For` и `X-Real-IP`. Если запрос проходит через прокси-сервер и веб-сервер не подменяет `REMOTE_ADDR`, метод возвращает адрес прокси.

## Примеры

**Пример.** Код выводит IP-адрес клиента текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$ip = Context::getCurrent()->getRequest()->getRemoteAddress();

echo $ip ?? 'No address';
```

Для запроса с адреса `10.10.20.9` код выведет `10.10.20.9`. При запуске из консоли код выведет `No address`.

## Смотрите также

- [HttpRequest::getUserAgent](get-user-agent.md)
- [HttpRequest::getHeader](get-header.md)
