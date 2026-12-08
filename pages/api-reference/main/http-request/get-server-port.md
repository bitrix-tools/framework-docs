---
title: Получить порт сервера HttpRequest::getServerPort
description: Метод HttpRequest::getServerPort возвращает порт сервера из переменной SERVER_PORT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getServerPort` возвращает порт, на котором веб-сервер принял запрос. Метод читает переменную сервера `SERVER_PORT` через `Server::getServerPort`.

Аналог в классическом API — элемент массива `$_SERVER['SERVER_PORT']`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getServerPort()
```

## Возвращаемое значение

Метод возвращает номер порта строкой, например `'80'` или `'443'`. Если переменной `SERVER_PORT` нет, например при запуске из консоли, метод возвращает `null`.

## Примеры

**Пример.** Код выводит порт текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$port = Context::getCurrent()->getRequest()->getServerPort();

echo $port ?? 'No port';
```

Для запроса на порт 80 код выведет `80`. При запуске из консоли код выведет `No port`.

## Смотрите также

- [HttpRequest::getHttpHost](get-http-host.md)
- [HttpRequest::isHttps](is-https.md)
