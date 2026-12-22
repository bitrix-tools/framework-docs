---
title: Заменить адрес запроса HttpContext::rewriteUri
description: Метод HttpContext::rewriteUri добавляет параметры из строки в запрос и заменяет в данных сервера REQUEST_URI и QUERY_STRING.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpContext::rewriteUri` меняет адрес запроса в контексте. Для этого `rewriteUri` выполняет два вызова:

1. [HttpRequest::modifyByQueryString](../http-request/modify-by-query-string.md) — добавляет в запрос параметры из строки `queryString`,
2. [Server::rewriteUri](../server/rewrite-uri.md) — заменяет в данных сервера `REQUEST_URI`, `QUERY_STRING` и при необходимости `REDIRECT_STATUS`.

Сигнатура метода в классе `Bitrix\Main\HttpContext`:

```php
public function rewriteUri($url, $queryString, $redirectStatus = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Задает новое значение `REQUEST_URI`, например `/catalog/index.php?unit=kg` |
| queryString\* | `string` | Задает строку параметров, например `unit=kg`. Метод добавляет параметры в запрос и записывает строку в `QUERY_STRING` |
| redirectStatus | `string` или `int` | Задает значение `REDIRECT_STATUS`. По умолчанию — `null`, метод не меняет `REDIRECT_STATUS` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не заменяет параметры запроса с теми же именами. Если параметр `unit` уже есть в запросе, после вызова он сохраняет прежнее значение.
- Строка `queryString` целиком заменяет `QUERY_STRING`, а в запрос только добавляет параметры.
- Метод меняет только объекты запроса и сервера. Массивы `$_GET`, `$_REQUEST` и `$_SERVER` остаются прежними.
- До вызова [Context::initialize](../context/initialize.md) метод завершается ошибкой `Error` с текстом `Call to a member function modifyByQueryString() on null`.

## Примеры

**Пример.** Код собирает отдельный контекст и меняет адрес запроса. Параметр `page` уже есть в запросе, поэтому метод не меняет его значение. Код не меняет контекст текущего запроса:

```php
<?php
use Bitrix\Main\HttpApplication;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'REQUEST_URI' => '/catalog/kg/?page=1',
    'QUERY_STRING' => 'page=1',
]);
$request = new HttpRequest($server, ['page' => '1'], [], [], []);

$context = new HttpContext(HttpApplication::getInstance());
$context->initialize($request, new HttpResponse(), $server);

$context->rewriteUri('/catalog/index.php?unit=kg&page=2', 'unit=kg&page=2');

echo $request->getRequestUri() . PHP_EOL;
echo $request->getQuery('unit') . ' ' . $request->getQuery('page') . PHP_EOL;
echo $server->get('QUERY_STRING');
```

Код выведет:

```text
/catalog/index.php?unit=kg&page=2
kg 1
unit=kg&page=2
```

## Смотрите также

- [Server::rewriteUri](../server/rewrite-uri.md)
- [HttpRequest::modifyByQueryString](../http-request/modify-by-query-string.md)
- [HttpContext::transferUri](transfer-uri.md)
