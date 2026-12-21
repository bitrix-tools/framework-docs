---
title: Получить код состояния HTTP Response::getStatusCode
description: Метод Response::getStatusCode возвращает код состояния ответа HTTP, например 200 или 404.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::getStatusCode` возвращает код состояния ответа HTTP, например `200` или `404`. Код хранится в коллекции заголовков ответа.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Response`:

```php
public function getStatusCode(): int
```

## Возвращаемое значение

Метод возвращает целое число — код состояния из коллекции заголовков. Конструктор задает код всегда, поэтому у ответа, созданного конструктором, значение есть. Если код в коллекции не задан, метод возвращает `0`.

## Особенности

- Метод читает код из коллекции заголовков, а не хранит его в отдельном свойстве. Значение меняет [withStatus](with-status.md) и методы [HttpHeaders](../../http-headers/index.md), которые возвращает `getHeadersCollection`.
- Код состояния и текст состояния хранятся раздельно. Текст возвращает [getReasonPhrase](get-reason-phrase.md).

## Примеры

**Пример.** Код создает ответ и выводит его код состояния:

```php
<?php
use Bitrix\Main\Web\Http\Response;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new Response(404);

echo $response->getStatusCode();
```

Код выведет `404`.

## Смотрите также

- [Response::withStatus](with-status.md)
- [Response::getReasonPhrase](get-reason-phrase.md)
- [HttpHeaders::getStatus](../../http-headers/get-status.md)
