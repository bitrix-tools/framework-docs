---
title: Сменить URI запроса Request::withUri
description: Метод Request::withUri возвращает копию запроса с другим URI и обновляет заголовок Host, если preserveHost не равен true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::withUri` возвращает копию запроса с другим URI. По умолчанию метод заменяет заголовок `Host` хостом нового URI.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Request`:

```php
public function withUri(UriInterface $uri, bool $preserveHost = false): RequestInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri\* | `Psr\Http\Message\UriInterface` | Задает новый URI, например объект [Uri](../../uri/index.md) |
| preserveHost | `bool` | Задает, сохранить ли заголовок `Host`. При `true` метод не меняет `Host`, если он уже есть. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Web\Http\Request`.

## Особенности

- Метод не меняет исходный объект. Он возвращает копию запроса с копиями URI и заголовков. Тело копии работает с тем же потоком, что и исходный запрос. Запись в тело копии меняет тело исходного запроса.
- В заголовок `Host` метод записывает только хост, без порта. Конструктор добавляет нестандартный порт, а `withUri` — нет. Для URI `http://api.example.org:8080/` заголовок будет `api.example.org`. Если порт важен, задайте заголовок сами методом `withHeader`.
- Если в новом URI нет хоста, например `/catalog/`, заголовок `Host` не меняется.
- Цель, заданная методом [withRequestTarget](with-request-target.md), сохраняется.

## Примеры

**Пример.** Код переносит запрос на другой хост и выводит заголовок `Host`:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('GET', new Uri('https://example.com/api/'));
$moved = $request->withUri(new Uri('https://api.example.org/v2/'));
$kept = $request->withUri(new Uri('https://api.example.org/v2/'), true);

echo $moved->getHeaderLine('Host') . ' ' . $kept->getHeaderLine('Host');
```

Код выведет `api.example.org example.com`.

## Смотрите также

- [Request::getUri](get-uri.md)
- [Request::withRequestTarget](with-request-target.md)
