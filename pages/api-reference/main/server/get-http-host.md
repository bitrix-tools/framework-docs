---
title: Получить хост из заголовка Host Server::getHttpHost
description: Метод Server::getHttpHost возвращает хост запроса — значение HTTP_HOST из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getHttpHost` возвращает хост запроса — значение `HTTP_HOST` из данных сервера. Значение приходит из заголовка `Host`, который передал клиент, и может содержать порт, например `example.ru:8080`.

Аналог в классическом API — элемент массива `$_SERVER['HTTP_HOST']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getHttpHost()
```

## Возвращаемое значение

Метод возвращает строку из `HTTP_HOST` как есть, вместе с портом. Если ключа нет, например при запуске из консоли, метод возвращает `null`.

Метод [HttpRequest::getHttpHost](../http-request/get-http-host.md) возвращает хост без порта.

Значение задает клиент. Перед выводом в HTML экранируйте его.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `HTTP_HOST` и пустой объект, затем выводит хост из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['HTTP_HOST' => 'example.ru:8080']);
$emptyServer = new Server([]);

var_dump($server->getHttpHost(), $emptyServer->getHttpHost());
```

Код выведет:

```text
string(15) "example.ru:8080"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::getHttpHost](../http-request/get-http-host.md)
- [Server::getServerName](get-server-name.md)
- [Context::getServer](../context/get-server.md)
