---
title: Задать цель запроса Request::withRequestTarget
description: Метод Request::withRequestTarget возвращает копию запроса с заданной целью запроса, например * для OPTIONS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::withRequestTarget` возвращает копию запроса с заданной целью. Цель нужна в особых случаях, например `*` для запроса `OPTIONS` ко всему серверу.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Request`:

```php
public function withRequestTarget(string $requestTarget): RequestInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| requestTarget\* | `string` | Задает цель запроса, например `*` или `/api/v1/status` |

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Web\Http\Request`.

## Особенности

- Метод не меняет исходный объект. Он возвращает копию запроса с копиями URI и заголовков. Тело копии работает с тем же потоком, что и исходный запрос. Запись в тело копии меняет тело исходного запроса.
- Метод не проверяет значение. Пробелы и переводы строк в цели сломают стартовую строку запроса, если клиент PSR-18 использует цель.
- Заданная цель сохраняется и после [withUri](with-uri.md).
- При отправке через [HttpClient::sendRequest](../../http-client/send-request.md) клиент пересобирает запрос и заданную цель не учитывает. Запрос строится по URI.

## Примеры

**Пример.** Код задает цель и сравнивает ее с исходным запросом:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('OPTIONS', new Uri('https://example.com/api/'));
$serverRequest = $request->withRequestTarget('*');

echo $request->getRequestTarget() . ' ' . $serverRequest->getRequestTarget();
```

Код выведет `/api/ *`.

## Смотрите также

- [Request::getRequestTarget](get-request-target.md)
