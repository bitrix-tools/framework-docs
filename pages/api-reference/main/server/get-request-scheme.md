---
title: Получить схему запроса Server::getRequestScheme
description: Метод Server::getRequestScheme возвращает схему запроса — значение REQUEST_SCHEME из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getRequestScheme` возвращает схему запроса — значение `REQUEST_SCHEME` из данных сервера.

Аналог в классическом API — элемент массива `$_SERVER['REQUEST_SCHEME']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getRequestScheme()
```

## Возвращаемое значение

Метод возвращает строку из `REQUEST_SCHEME`, например `https`. Если ключа нет, метод возвращает `null`.

Метод не вычисляет схему по порту или переменной `HTTPS`, а только читает значение, которое передал веб-сервер. Чтобы проверить, пришел ли запрос по HTTPS, используйте метод [HttpRequest::isHttps](../http-request/is-https.md).

## Примеры

**Пример.** Код создает объект сервера с подставным значением `REQUEST_SCHEME` и пустой объект, затем выводит схему из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['REQUEST_SCHEME' => 'https']);
$emptyServer = new Server([]);

var_dump($server->getRequestScheme(), $emptyServer->getRequestScheme());
```

Код выведет:

```text
string(5) "https"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::isHttps](../http-request/is-https.md)
- [Server::getServerPort](get-server-port.md)
- [Context::getServer](../context/get-server.md)
