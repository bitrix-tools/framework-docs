---
title: Передать запрос другому файлу Server::transferUri
description: Метод Server::transferUri записывает в данные сервера путь к файлу REAL_FILE_PATH и добавляет параметры в конец QUERY_STRING.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::transferUri` записывает в данные сервера путь к файлу, который обработает запрос, — ключ `REAL_FILE_PATH`. Если передать строку параметров, метод добавляет ее в конец `QUERY_STRING`.

Метод меняет только данные сервера. Чтобы параметры из строки попали и в запрос, вызывайте метод [HttpContext::transferUri](../http-context/transfer-uri.md).

В классическом API обработчик адресов `urlrewrite.php` записывает путь в элемент массива `$_SERVER['REAL_FILE_PATH']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function transferUri($url, $queryString = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Задает путь к файлу от корня сайта, например `/catalog/index.php`. Метод записывает его в `REAL_FILE_PATH` |
| queryString | `string` | Задает параметры, которые метод добавит в конец `QUERY_STRING` через `&`, например `unit=kg`. По умолчанию — пустая строка, метод не меняет `QUERY_STRING` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не заменяет `QUERY_STRING`, а дописывает параметры. Если ключа `QUERY_STRING` нет, а строка параметров не пустая, метод создает ключ.
- Метод не проверяет, что файл существует.
- Если запрос открыл файл `/bitrix/urlrewrite.php`, `/bitrix/routing_index.php` или `/404.php`, метод [HttpRequest::getScriptFile](../http-request/get-script-file.md) возвращает путь из `REAL_FILE_PATH`.
- Метод меняет только объект. Массив `$_SERVER` остается прежним.

## Примеры

**Пример.** Код передает запрос к обработчику адресов в файл каталога. Код работает с отдельным объектом сервера и не меняет данные текущего запроса:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'SCRIPT_NAME' => '/bitrix/urlrewrite.php',
    'QUERY_STRING' => 'page=2',
]);
$request = new HttpRequest($server, [], [], [], []);

$server->transferUri('/catalog/index.php', 'unit=kg');

echo $server->get('QUERY_STRING') . PHP_EOL;
echo $request->getScriptFile();
```

Код выведет:

```text
page=2&unit=kg
/catalog/index.php
```

## Смотрите также

- [HttpContext::transferUri](../http-context/transfer-uri.md)
- [Server::rewriteUri](rewrite-uri.md)
- [HttpRequest::getScriptFile](../http-request/get-script-file.md)
