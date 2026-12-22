---
title: Получить HTTP-метод запроса Server::getRequestMethod
description: Метод Server::getRequestMethod возвращает HTTP-метод запроса — значение REQUEST_METHOD из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getRequestMethod` возвращает HTTP-метод запроса — значение `REQUEST_METHOD` из данных сервера. Метод [HttpRequest::getRequestMethod](../http-request/get-request-method.md) возвращает то же значение.

Аналог в классическом API — элемент массива `$_SERVER['REQUEST_METHOD']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getRequestMethod()
```

## Возвращаемое значение

Метод возвращает строку из `REQUEST_METHOD`, например `GET` или `POST`. Если ключа нет, например при запуске из консоли, метод возвращает `null`.

Метод [HttpRequest::isPost](../http-request/is-post.md) сравнивает это значение со строкой `POST`.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `REQUEST_METHOD` и пустой объект, затем выводит HTTP-метод из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['REQUEST_METHOD' => 'POST']);
$emptyServer = new Server([]);

var_dump($server->getRequestMethod(), $emptyServer->getRequestMethod());
```

Код выведет:

```text
string(4) "POST"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [HttpRequest::getRequestMethod](../http-request/get-request-method.md)
- [HttpRequest::isPost](../http-request/is-post.md)
- [Context::getServer](../context/get-server.md)
