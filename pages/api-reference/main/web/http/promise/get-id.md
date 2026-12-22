---
title: Получить идентификатор обещания Promise::getId
description: Метод Promise::getId возвращает строковый идентификатор обещания. По нему HttpClient::wait возвращает ответы в массиве.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::getId` возвращает идентификатор обещания. По этому идентификатору [HttpClient::wait](../../http-client/wait.md) раскладывает ответы в массиве.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function getId(): string
```

## Возвращаемое значение

Метод возвращает строку идентификатора. У реализации `Curl\Promise` это хеш дескриптора curl, у `Socket\Promise` — хеш самого объекта обещания.

## Особенности

- Идентификатор задает конструктор реализации. Базовый класс хранит пустую строку, пока наследник не запишет значение.
- Значение уникально, пока объект существует. После его удаления PHP может выдать тот же идентификатор другому обещанию. Формат идентификатора не документирован: используйте его как ключ, а не разбирайте.

## Примеры

**Пример.** Код проверяет, что ответ в массиве лежит под идентификатором обещания:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$client = new HttpClient();
$promise = $client->sendAsyncRequest(new Request('GET', new Uri('https://postman-echo.com/get?demo=1')));

$responses = $client->wait();

var_dump(isset($responses[$promise->getId()]));
```

Код выведет `bool(true)`.

## Смотрите также

- [HttpClient::wait](../../http-client/wait.md)
- [Promise::getRequest](get-request.md)
