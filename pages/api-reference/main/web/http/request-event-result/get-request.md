---
title: Получить запрос результата RequestEventResult::getRequest
description: Метод RequestEventResult::getRequest возвращает запрос, который клиент отправит вместо исходного.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RequestEventResult::getRequest` возвращает запрос, который обработчик передал в результат.

Сигнатура метода в классе `Bitrix\Main\Web\Http\RequestEventResult`:

```php
public function getRequest(): RequestInterface
```

## Возвращаемое значение

Метод возвращает объект запроса `Psr\Http\Message\RequestInterface`.

## Особенности

- Метод возвращает тот же объект, что передали в конструктор, а не копию.
- Метод вызывает [HttpClient](../../http-client/index.md) для каждого результата события.

## Примеры

**Пример.** Код создает результат и выводит адрес запроса:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\RequestEventResult;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('GET', new Uri('https://example.ru/api/orders/'));
$result = new RequestEventResult($request);

echo $result->getRequest()->getUri()->getPath();
```

Код выведет `/api/orders/`.

## Смотрите также

- [RequestEventResult::__construct](construct.md)
- [RequestEvent](../request-event/index.md)
