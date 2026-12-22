---
title: Получить адрес запроса Server::getRequestUri
description: Метод Server::getRequestUri возвращает адрес запроса — значение REQUEST_URI из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getRequestUri` возвращает адрес запроса — значение `REQUEST_URI` из данных сервера. Адрес содержит путь и строку параметров, например `/catalog/?unit=kg`. Метод [HttpRequest::getRequestUri](../http-request/get-request-uri.md) возвращает то же значение.

Аналог в классическом API — элемент массива `$_SERVER['REQUEST_URI']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getRequestUri()
```

## Возвращаемое значение

Метод возвращает строку из `REQUEST_URI` без декодирования. Если ключа нет, например при запуске из консоли, метод возвращает `null`.

После вызова метода [rewriteUri](rewrite-uri.md) метод `getRequestUri` возвращает новый адрес. Метод [HttpRequest::getDecodedUri](../http-request/get-decoded-uri.md) возвращает декодированный адрес.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `REQUEST_URI` и пустой объект, затем выводит адрес запроса из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['REQUEST_URI' => '/catalog/?unit=kg']);
$emptyServer = new Server([]);

var_dump($server->getRequestUri(), $emptyServer->getRequestUri());
```

Код выведет:

```text
string(17) "/catalog/?unit=kg"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::getRequestUri](../http-request/get-request-uri.md)
- [Server::rewriteUri](rewrite-uri.md)
- [Context::getServer](../context/get-server.md)
