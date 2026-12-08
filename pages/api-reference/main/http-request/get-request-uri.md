---
title: Получить запрошенный адрес HttpRequest::getRequestUri
description: Метод HttpRequest::getRequestUri возвращает путь и строку запроса из переменной сервера REQUEST_URI без декодирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getRequestUri` возвращает адрес, который запросил клиент, — путь и строку запроса, например `/catalog/?unit=kg`. Метод читает переменную сервера `REQUEST_URI` через `Server::getRequestUri`.

Аналог в классическом API — элемент массива `$_SERVER['REQUEST_URI']`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getRequestUri()
```

## Возвращаемое значение

Метод возвращает адрес строкой как есть. Символы в пути остаются закодированными, например `%D0%B0`. Схемы и хоста в строке нет.

Если переменной `REQUEST_URI` нет, например при запуске из консоли, метод возвращает `null`.

## Особенности

Если страницу открыли через правило `urlrewrite.php`, метод возвращает адрес, который запросил клиент, а не путь к файлу-обработчику. Файл-обработчик возвращает метод [getScriptFile](get-script-file.md).

Адрес с декодированным путем возвращает метод [getDecodedUri](get-decoded-uri.md).

## Примеры

**Пример.** Код создает запрос и разбирает адрес классом `Uri`:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_URI' => '/catalog/units/?unit=kg&sort=10']),
    [],
    [],
    [],
    []
);

$uri = new Uri($request->getRequestUri());

echo $request->getRequestUri() . ' ' . $uri->getPath();
```

Код выведет `/catalog/units/?unit=kg&sort=10 /catalog/units/`.

## Смотрите также

- [HttpRequest::getDecodedUri](get-decoded-uri.md)
- [Request::getRequestedPage](../request/get-requested-page.md)
- [Uri](../web/uri/index.md)
