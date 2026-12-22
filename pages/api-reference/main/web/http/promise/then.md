---
title: Зарегистрировать обработчики Promise::then
description: Метод Promise::then регистрирует обработчики результата и отказа. Возвращает новый пустой объект, а не обещание с результатом обработчика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::then` регистрирует обработчики, которые вызовутся, когда запрос завершится. Обработчики хранятся в самом обещании.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function then(?callable $onFulfilled = null, ?callable $onRejected = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| onFulfilled | `callable` \| `null` | Обработчик ответа. Получает объект ответа |
| onRejected | `callable` \| `null` | Обработчик отказа. Получает объект исключения `ClientException` и должен вернуть или выбросить `ClientException` |

## Возвращаемое значение

Метод возвращает новый объект того же класса, созданный с тем же обработчиком запроса и той же очередью. Новый объект не связан с результатом обработчиков и навсегда остается в состоянии `pending`. Не вызывайте у него [wait](wait.md): метод завершится ошибкой PHP. Ждите исходное обещание.

## Особенности

- Метод не строит цепочку, как в Promises/A+. Обработчик второго `then` не получит результат первого: у нового объекта свои списки обработчиков, а результат обработчика в них не передается. Регистрируйте обработчики на одном обещании или сохраняйте результат сами.
- Если обещание уже выполнено, обработчик ответа метод вызывает сразу, а его результат не использует. Если уже отклонено, сразу вызывает обработчик отказа и записывает его результат как новое исключение.
- Если обещание еще выполняется, обработчики добавляются в список и вызовутся в [fulfill](fulfill.md) или [reject](reject.md) в порядке регистрации.

## Примеры

**Пример.** Код регистрирует два обработчика и проверяет, что `then` вернул другой объект:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

$calls = 0;
$promise->then(function ($response) use (&$calls) {
    $calls++;
});
$promise->then(function ($response) use (&$calls) {
    $calls++;
});

$next = $promise->then(null);
var_dump($next === $promise);

$client->wait();
echo $calls;
```

Код выведет:

```text
bool(false)
2
```

## Смотрите также

- [Promise::fulfill](fulfill.md)
- [Promise::reject](reject.md)
- [HttpClient::sendAsyncRequest](../../http-client/send-async-request.md)
