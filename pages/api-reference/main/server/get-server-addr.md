---
title: Получить IP-адрес сервера Server::getServerAddr
description: Метод Server::getServerAddr возвращает IP-адрес сервера — значение SERVER_ADDR из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getServerAddr` возвращает IP-адрес сервера — значение `SERVER_ADDR` из данных сервера.

Аналог в классическом API — элемент массива `$_SERVER['SERVER_ADDR']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getServerAddr()
```

## Возвращаемое значение

Метод возвращает строку из `SERVER_ADDR`. Если ключа нет, например при запуске из консоли, метод возвращает `null`.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `SERVER_ADDR` и пустой объект, затем выводит IP-адрес сервера из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['SERVER_ADDR' => '192.0.2.10']);
$emptyServer = new Server([]);

var_dump($server->getServerAddr(), $emptyServer->getServerAddr());
```

Код выведет:

```text
string(10) "192.0.2.10"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [Server::getRemoteAddr](get-remote-addr.md)
- [Server::getServerPort](get-server-port.md)
- [Context::getServer](../context/get-server.md)
