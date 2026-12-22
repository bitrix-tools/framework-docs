---
title: Получить обработчик запроса Promise::getHandler
description: Абстрактный метод Promise::getHandler возвращает обработчик, который выполняет запрос. Реализации возвращают Curl\Handler или Socket\Handler.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::getHandler` возвращает обработчик, который выполняет запрос обещания. Метод абстрактный, реализацию задает наследник.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
abstract public function getHandler()
```

## Возвращаемое значение

Метод возвращает обработчик: `Bitrix\Main\Web\Http\Curl\Handler` или `Bitrix\Main\Web\Http\Socket\Handler`. Тип зависит от того, чем клиент выполняет запросы.

## Особенности

- Тип возвращаемого значения в сигнатуре не объявлен: реализация `Curl\Promise` возвращает `Curl\Handler`, реализация `Socket\Promise` — `Socket\Handler`.
- Клиент выполняет запросы через сокеты, пока не включена опция `useCurl`. Поэтому по умолчанию обещание создается для обработчика `Socket\Handler`. Объект `Curl\Promise` появляется, когда клиент создан с опцией `useCurl` = `true` и в PHP есть расширение curl.
- Очередь запросов вызывает метод, чтобы получить дескриптор или сокет обработчика.

## Примеры

**Пример.** Код выводит класс обработчика асинхронного запроса клиента по умолчанию:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

echo get_class($promise->getHandler()) . PHP_EOL;

$promise->wait();
```

Код выведет `Bitrix\Main\Web\Http\Socket\Handler`.

**Пример.** С опцией `useCurl` клиент выполняет запрос через curl:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient(['useCurl' => true]);
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

echo get_class($promise->getHandler()) . PHP_EOL;

$promise->wait();
```

Код выведет `Bitrix\Main\Web\Http\Curl\Handler`.

## Смотрите также

- [Promise::getRequest](get-request.md)
- [HttpClient::sendAsyncRequest](../../http-client/send-async-request.md)
