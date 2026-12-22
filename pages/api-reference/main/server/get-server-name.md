---
title: Получить имя сервера Server::getServerName
description: Метод Server::getServerName возвращает имя сервера — значение SERVER_NAME из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getServerName` возвращает имя сервера — значение `SERVER_NAME` из данных сервера. Имя сервера приходит из конфигурации веб-сервера, а не из заголовка запроса.

Аналог в классическом API — элемент массива `$_SERVER['SERVER_NAME']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getServerName()
```

## Возвращаемое значение

Метод возвращает строку из `SERVER_NAME`. Если ключа нет, метод возвращает `null`.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `SERVER_NAME` и пустой объект, затем выводит имя сервера из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['SERVER_NAME' => 'example.ru']);
$emptyServer = new Server([]);

var_dump($server->getServerName(), $emptyServer->getServerName());
```

Код выведет:

```text
string(10) "example.ru"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [Server::getHttpHost](get-http-host.md)
- [Server::getServerAddr](get-server-addr.md)
- [Context::getServer](../context/get-server.md)
