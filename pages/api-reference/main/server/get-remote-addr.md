---
title: Получить IP-адрес клиента Server::getRemoteAddr
description: Метод Server::getRemoteAddr возвращает IP-адрес клиента — значение REMOTE_ADDR из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getRemoteAddr` возвращает IP-адрес клиента — значение `REMOTE_ADDR` из данных сервера. Метод [HttpRequest::getRemoteAddress](../http-request/get-remote-address.md) читает то же значение.

Аналог в классическом API — элемент массива `$_SERVER['REMOTE_ADDR']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getRemoteAddr()
```

## Возвращаемое значение

Метод возвращает строку из `REMOTE_ADDR`. Если ключа нет, например при запуске из консоли, метод возвращает `null`.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `REMOTE_ADDR` и пустой объект, затем выводит IP-адрес клиента из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['REMOTE_ADDR' => '192.0.2.25']);
$emptyServer = new Server([]);

var_dump($server->getRemoteAddr(), $emptyServer->getRemoteAddr());
```

Код выведет:

```text
string(10) "192.0.2.25"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::getRemoteAddress](../http-request/get-remote-address.md)
- [Server::getServerAddr](get-server-addr.md)
- [Context::getServer](../context/get-server.md)
