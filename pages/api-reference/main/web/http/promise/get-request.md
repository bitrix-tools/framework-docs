---
title: Получить запрос обещания Promise::getRequest
description: Метод Promise::getRequest возвращает запрос, который выполняет обещание.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::getRequest` возвращает запрос, который выполняет обещание.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function getRequest(): RequestInterface
```

## Возвращаемое значение

Метод возвращает объект запроса `Psr\Http\Message\RequestInterface`. Его хранит обработчик запроса.

## Особенности

- Метод не копирует запрос, а возвращает тот, что записан в обработчике.
- Метод вызывает у обработчика `getRequest`. Если обработчик такого метода не имеет, вызов завершится ошибкой.

## Примеры

**Пример.** Код выводит метод и путь запроса обещания:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

echo $promise->getRequest()->getMethod() . ' ' . $promise->getRequest()->getUri()->getPath() . PHP_EOL;

$promise->wait();
```

Код выведет `GET /get`.

## Смотрите также

- [Promise::getHandler](get-handler.md)
- [Promise::getId](get-id.md)
