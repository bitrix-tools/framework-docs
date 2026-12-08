---
title: Проверить, что запрос пришел по HTTPS HttpRequest::isHttps
description: Метод HttpRequest::isHttps проверяет порт 443, переменную сервера HTTPS и параметр https_request в .settings.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::isHttps` проверяет, что запрос пришел по протоколу HTTPS. По результату код строит абсолютные ссылки со схемой `https` или `http`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function isHttps()
```

## Возвращаемое значение

Метод возвращает `true`, если выполнено одно из условий:

- переменная сервера `SERVER_PORT` равна `443`,
- переменная сервера `HTTPS` не пустая и не равна `off` в любом регистре,
- параметр `https_request` в файле `.settings.php` равен `true`.

Иначе метод возвращает `false`.

## Особенности

Если параметр `https_request` включен, метод возвращает `true` для всех запросов сайта, даже если порт и переменная `HTTPS` не показывают HTTPS. Метод сравнивает параметр строго с `true`, поэтому строка `'Y'` или число `1` не подходят.

## Примеры

**Пример.** Код создает запросы с разными переменными сервера и проверяет протокол:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$servers = [
    'port 443' => ['SERVER_PORT' => '443'],
    'HTTPS on' => ['SERVER_PORT' => '8443', 'HTTPS' => 'on'],
    'HTTPS off' => ['SERVER_PORT' => '80', 'HTTPS' => 'off'],
];

foreach ($servers as $label => $server)
{
    $request = new HttpRequest(new Server($server), [], [], [], []);
    echo $label . ': ' . ($request->isHttps() ? 'yes' : 'no') . ' ';
}
```

Если параметр `https_request` в `.settings.php` не задан, код выведет `port 443: yes HTTPS on: yes HTTPS off: no`.

## Смотрите также

- [HttpRequest::getHttpHost](get-http-host.md)
- [HttpRequest::getServerPort](get-server-port.md)
