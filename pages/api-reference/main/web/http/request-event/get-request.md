---
title: Получить запрос события RequestEvent::getRequest
description: Метод RequestEvent::getRequest возвращает запрос до обработчиков. Измененный запрос обработчик возвращает объектом RequestEventResult.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RequestEvent::getRequest` возвращает запрос, который клиент собрал до вызова обработчиков.

Сигнатура метода в классе `Bitrix\Main\Web\Http\RequestEvent`:

```php
public function getRequest(): RequestInterface
```

## Возвращаемое значение

Метод возвращает объект запроса `Psr\Http\Message\RequestInterface`.

## Особенности

- Запрос соответствует стандарту PSR-7. Методы вида `withHeader` возвращают копию, поэтому измененный запрос обработчик передает в [RequestEventResult](../request-event-result/index.md). Исключение — коллекция из `getHeadersCollection`: ее изменения сразу попадают в запрос.
- Метод возвращает запрос до обработчиков. Если обработчиков несколько, каждый получает запрос, собранный клиентом, а не результат предыдущего обработчика.

## Примеры

**Пример.** Код подписывает обработчик, добавляет заголовок и выводит его из ответа:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\Web\Http\RequestEventResult;
use Bitrix\Main\Web\HttpClient;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

EventManager::getInstance()->addEventHandler('main', 'OnHttpClientBuildRequest', function ($event) {
    $request = $event->getRequest()->withHeader('X-Demo', '42');

    return new RequestEventResult($request);
});

$client = new HttpClient();
$response = json_decode($client->get('https://postman-echo.com/get?demo=1'), true);

echo $response['headers']['x-demo'];
```

Код выведет `42`.

## Смотрите также

- [RequestEventResult](../request-event-result/index.md)
- [RequestEvent::getClient](get-client.md)
- [HTTP-клиент](../../../../../advanced/http-client.md)
