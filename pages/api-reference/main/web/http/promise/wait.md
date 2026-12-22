---
title: Дождаться ответа Promise::wait
description: Метод Promise::wait ждет завершения запроса и возвращает ответ. При отказе выбрасывает ClientException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::wait` ждет, когда очередь выполнит запрос, и возвращает ответ.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function wait($unwrap = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| unwrap | `bool` | `true` — вернуть ответ или выбросить исключение. `false` — только дождаться, вернуть `null`. По умолчанию — `true` |

## Возвращаемое значение

При `unwrap` = `true` метод возвращает объект ответа `Psr\Http\Message\ResponseInterface`. При `unwrap` = `false` возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\Web\Http\ClientException` | Обещание отклонено, а параметр `unwrap` равен `true` |

## Особенности

- Метод передает себя очереди: `$this->queue->wait($this)`. Очередь выполняет запросы, пока это обещание не завершится.
- Исключение метод не создает. Он выбрасывает то, что записано в обещании при отказе, поэтому его обрабатывают как `ClientException`.
- Повторный вызов возвращает сохраненный результат. Если в очереди остались другие запросы, метод сначала дождется их всех.

## Примеры

**Пример.** Код ждет ответ и выводит код состояния:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

$response = $promise->wait();

echo $response->getStatusCode() . PHP_EOL;
var_dump($promise->wait(false));
```

Код выведет:

```text
200
NULL
```

## Смотрите также

- [Promise::getState](get-state.md)
- [HttpClient::wait](../../http-client/wait.md)
