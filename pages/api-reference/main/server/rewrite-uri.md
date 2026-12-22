---
title: Заменить адрес запроса Server::rewriteUri
description: Метод Server::rewriteUri заменяет в данных сервера адрес запроса REQUEST_URI, строку параметров QUERY_STRING и при необходимости REDIRECT_STATUS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::rewriteUri` заменяет в данных сервера адрес запроса `REQUEST_URI` и строку параметров `QUERY_STRING`. Третьим аргументом можно задать `REDIRECT_STATUS`.

Метод меняет только данные сервера. Чтобы параметры из новой строки попали и в запрос, вызывайте метод [HttpContext::rewriteUri](../http-context/rewrite-uri.md).

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function rewriteUri($url, $queryString, $redirectStatus = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Задает новое значение `REQUEST_URI`, например `/catalog/index.php?unit=kg` |
| queryString\* | `string` | Задает новое значение `QUERY_STRING`, например `unit=kg`. Метод заменяет прежнюю строку целиком |
| redirectStatus | `string` или `int` | Задает значение `REDIRECT_STATUS`, например `200`. По умолчанию — `null`, метод не меняет `REDIRECT_STATUS` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не проверяет адрес и строку параметров.
- Значения `0` и пустая строка в `redirectStatus` работают как `null` — метод не меняет `REDIRECT_STATUS`.
- Метод меняет только объект. Массив `$_SERVER` остается прежним.
- В текущем запросе контекст и запрос хранят один и тот же объект сервера. После вызова `rewriteUri` методы [getRequestUri](get-request-uri.md) и [HttpRequest::getRequestUri](../http-request/get-request-uri.md) возвращают новый адрес.

## Примеры

**Пример.** Код заменяет адрес у отдельного объекта сервера и не меняет данные текущего запроса:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'REQUEST_URI' => '/catalog/kg/',
    'QUERY_STRING' => '',
]);

$server->rewriteUri('/catalog/index.php?unit=kg', 'unit=kg', 200);

echo $server->getRequestUri() . PHP_EOL;
echo $server->get('QUERY_STRING') . PHP_EOL;
echo $server->get('REDIRECT_STATUS');
```

Код выведет:

```text
/catalog/index.php?unit=kg
unit=kg
200
```

## Смотрите также

- [HttpContext::rewriteUri](../http-context/rewrite-uri.md)
- [Server::transferUri](transfer-uri.md)
- [Server::getRequestUri](get-request-uri.md)
