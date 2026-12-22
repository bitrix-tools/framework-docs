---
title: Получить порт сервера Server::getServerPort
description: Метод Server::getServerPort возвращает порт сервера — значение SERVER_PORT из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getServerPort` возвращает порт сервера — значение `SERVER_PORT` из данных сервера. Метод [HttpRequest::getServerPort](../http-request/get-server-port.md) читает то же значение.

Аналог в классическом API — элемент массива `$_SERVER['SERVER_PORT']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getServerPort()
```

## Возвращаемое значение

Метод возвращает значение без приведения к числу, например строку `'443'`. Если ключа нет, метод возвращает `null`.

Метод [HttpRequest::isHttps](../http-request/is-https.md) считает запрос защищенным, если порт равен `443`.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `SERVER_PORT` и пустой объект, затем выводит порт из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['SERVER_PORT' => '443']);
$emptyServer = new Server([]);

var_dump($server->getServerPort(), $emptyServer->getServerPort());
```

Код выведет:

```text
string(3) "443"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::getServerPort](../http-request/get-server-port.md)
- [HttpRequest::isHttps](../http-request/is-https.md)
- [Context::getServer](../context/get-server.md)
