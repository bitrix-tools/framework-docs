---
title: Создать событие RequestEvent::__construct
description: Конструктор RequestEvent::__construct принимает клиент, запрос и тип события и передает модуль main в родительский Event.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `RequestEvent::__construct` создает событие сборки запроса. Вызывать его вручную не нужно: событие создает [HttpClient](../../http-client/index.md) перед запросом.

Сигнатура метода в классе `Bitrix\Main\Web\Http\RequestEvent`:

```php
public function __construct(HttpClient $client, RequestInterface $request, string $type)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| client\* | `HttpClient` | Клиент, который отправляет запрос |
| request\* | `RequestInterface` | Запрос до обработчиков события |
| type\* | `string` | Тип события. Клиент передает `OnHttpClientBuildRequest` |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

- Конструктор передает в родительский [Event](../../../event/index.md) модуль `main` и полученный тип события. Обработчики подписываются на модуль `main` и этот тип.
- Конструктор запоминает клиент и запрос и не отправляет событие. Отправляет его метод `send`.

## Примеры

**Пример.** Код создает событие и выводит его тип:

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

echo $event->getEventType();
```

Код выведет `OnHttpClientBuildRequest`.

## Смотрите также

- [RequestEvent::getClient](get-client.md)
- [RequestEvent::getRequest](get-request.md)
