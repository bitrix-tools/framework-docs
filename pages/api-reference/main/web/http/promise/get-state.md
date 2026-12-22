---
title: Получить состояние обещания Promise::getState
description: Метод Promise::getState возвращает состояние обещания — pending, fulfilled или rejected.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::getState` возвращает текущее состояние обещания.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function getState()
```

## Возвращаемое значение

Метод возвращает строку состояния: `pending`, `fulfilled` или `rejected`. Значения совпадают с константами `Http\Promise\Promise`.

## Особенности

- Тип возвращаемого значения в сигнатуре не объявлен, но свойство состояния объявлено строкой.
- Состояние меняют только методы [fulfill](fulfill.md) и [reject](reject.md), их вызывает HTTP-клиент. Состояние меняется только во время ожидания. Если за это время истек таймаут, обещание переходит в `rejected`.

## Примеры

**Пример.** Код выводит состояние до и после ожидания ответа:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

echo $promise->getState() . PHP_EOL;

$promise->wait();

echo $promise->getState();
```

Код выведет:

```text
pending
fulfilled
```

## Смотрите также

- [Promise::wait](wait.md)
- [Promise::fulfill](fulfill.md)
- [Promise::reject](reject.md)
