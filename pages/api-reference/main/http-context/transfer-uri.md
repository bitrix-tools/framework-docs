---
title: Передать запрос другому файлу HttpContext::transferUri
description: Метод HttpContext::transferUri добавляет параметры из строки в запрос, записывает путь к файлу в REAL_FILE_PATH и дополняет QUERY_STRING.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpContext::transferUri` передает запрос другому файлу. Для этого `transferUri` выполняет два вызова:

1. [HttpRequest::modifyByQueryString](../http-request/modify-by-query-string.md) — добавляет в запрос параметры из строки `queryString`,
2. [Server::transferUri](../server/transfer-uri.md) — записывает путь к файлу в `REAL_FILE_PATH` и добавляет строку в конец `QUERY_STRING`.

Сигнатура метода в классе `Bitrix\Main\HttpContext`:

```php
public function transferUri($url, $queryString)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Задает путь к файлу от корня сайта, например `/catalog/index.php` |
| queryString\* | `string` | Задает строку параметров, например `unit=kg`. Пустая строка не меняет ни запрос, ни `QUERY_STRING` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- У метода [Server::transferUri](../server/transfer-uri.md) строка параметров необязательна, а у `HttpContext::transferUri` ее нужно передать всегда.
- Метод не заменяет параметры запроса с теми же именами, а только добавляет новые.
- Если запрос открыл файл `/bitrix/urlrewrite.php`, `/bitrix/routing_index.php` или `/404.php`, метод [HttpRequest::getScriptFile](../http-request/get-script-file.md) возвращает путь из `REAL_FILE_PATH`.
- Метод меняет только объекты запроса и сервера. Массивы `$_GET`, `$_REQUEST` и `$_SERVER` остаются прежними.
- До вызова [Context::initialize](../context/initialize.md) метод завершается ошибкой `Error` с текстом `Call to a member function modifyByQueryString() on null`.

## Примеры

**Пример.** Код собирает отдельный контекст для запроса к обработчику адресов и передает запрос файлу каталога. Код не меняет контекст текущего запроса:

```php
<?php
use Bitrix\Main\HttpApplication;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'SCRIPT_NAME' => '/bitrix/urlrewrite.php',
    'QUERY_STRING' => 'page=2',
]);
$request = new HttpRequest($server, ['page' => '2'], [], [], []);

$context = new HttpContext(HttpApplication::getInstance());
$context->initialize($request, new HttpResponse(), $server);

$context->transferUri('/catalog/index.php', 'unit=kg');

echo $request->getScriptFile() . PHP_EOL;
echo $request->getQuery('unit') . PHP_EOL;
echo $server->get('QUERY_STRING');
```

Код выведет:

```text
/catalog/index.php
kg
page=2&unit=kg
```

## Смотрите также

- [Server::transferUri](../server/transfer-uri.md)
- [HttpRequest::getScriptFile](../http-request/get-script-file.md)
- [HttpContext::rewriteUri](rewrite-uri.md)
