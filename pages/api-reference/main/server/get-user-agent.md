---
title: Получить заголовок User-Agent Server::getUserAgent
description: Метод Server::getUserAgent возвращает заголовок User-Agent — значение HTTP_USER_AGENT из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getUserAgent` возвращает заголовок `User-Agent` — значение `HTTP_USER_AGENT` из данных сервера. Метод [HttpRequest::getUserAgent](../http-request/get-user-agent.md) читает то же значение.

Аналог в классическом API — элемент массива `$_SERVER['HTTP_USER_AGENT']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getUserAgent()
```

## Возвращаемое значение

Метод возвращает строку заголовка как есть. Если заголовка нет, например при запуске из консоли, метод возвращает `null`.

Значение задает клиент. Перед выводом в HTML экранируйте его.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `HTTP_USER_AGENT` и пустой объект, затем выводит заголовок `User-Agent` из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['HTTP_USER_AGENT' => 'ExampleClient/1.0']);
$emptyServer = new Server([]);

var_dump($server->getUserAgent(), $emptyServer->getUserAgent());
```

Код выведет:

```text
string(17) "ExampleClient/1.0"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::getUserAgent](../http-request/get-user-agent.md)
- [Server::getRemoteAddr](get-remote-addr.md)
- [Context::getServer](../context/get-server.md)
