---
title: Получить клиент события RequestEvent::getClient
description: Метод RequestEvent::getClient возвращает HTTP-клиент, который отправляет запрос. Обработчик может изменить настройки клиента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RequestEvent::getClient` возвращает HTTP-клиент, который отправляет запрос.

Сигнатура метода в классе `Bitrix\Main\Web\Http\RequestEvent`:

```php
public function getClient(): HttpClient
```

## Возвращаемое значение

Метод возвращает объект [HttpClient](../../http-client/index.md), который создал событие.

## Особенности

- Метод возвращает сам клиент, а не копию. Таймауты, адрес прокси и параметры SSL, заданные в обработчике, действуют на текущий и следующие запросы клиента.
- Заголовки, cookie, версия протокола и сжатие к этому моменту уже записаны в запрос. Меняйте их в самом запросе и возвращайте его через [RequestEventResult](../request-event-result/index.md).
- Клиент передается в конструкторе события и не меняется.

## Примеры

**Пример.** Код создает событие и выводит класс клиента:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\RequestEvent;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$request = new Request('GET', new Uri('https://example.ru/api/orders/'));
$event = new RequestEvent($client, $request, 'OnHttpClientBuildRequest');

echo get_class($event->getClient());
```

Код выведет `Bitrix\Main\Web\HttpClient`.

## Смотрите также

- [RequestEvent::getRequest](get-request.md)
- [HttpClient](../../http-client/index.md)
