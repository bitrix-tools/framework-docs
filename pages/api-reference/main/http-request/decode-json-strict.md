---
title: Разобрать тело запроса в формате JSON с исключением при ошибке HttpRequest::decodeJsonStrict
description: Метод HttpRequest::decodeJsonStrict разбирает тело запроса в формате JSON и выбрасывает исключение, если тело не в формате JSON или содержит не объект и не массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::decodeJsonStrict` разбирает тело запроса как JSON и сохраняет данные для метода [getJsonList](get-json-list.md). В отличие от [decodeJson](decode-json.md), при ошибке метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function decodeJsonStrict(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Метод [isJson](is-json.md) вернул `false`. Сообщение `Input is not valid JSON` |
| `Bitrix\Main\ArgumentException` | Тело запроса не удалось разобрать как JSON, в том числе пустое тело. Исключение выбрасывает метод [Json::decode](../web/json/decode.md) |
| `Bitrix\Main\SystemException` | Тело разобрано, но содержит не объект и не массив, например число. Сообщение `Decoded JSON is not an array` |

## Особенности

Если данные `getJsonList` уже не пустые, метод не читает тело и не меняет данные. Для текущего запроса ядро заполняет данные в начале работы методом `decodeJson`. Поэтому для корректного тела JSON метод только проверяет заголовок `Content-Type`.

## Примеры

**Пример.** Код проверяет тело запроса и возвращает ошибку, если тело не JSON. В консоли тела запроса нет, поэтому код подменяет тело в наследнике класса:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\SystemException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoJsonRequest extends HttpRequest
{
    public static $body = '';

    public static function getInput()
    {
        return static::$body;
    }
}

$cases = [
    ['text/plain', '{"code":"kg"}'],
    ['application/json', '{broken'],
    ['application/json', '5'],
    ['application/json', '{"code":"kg"}'],
];

foreach ($cases as [$type, $body])
{
    DemoJsonRequest::$body = $body;
    $request = new DemoJsonRequest(new Server(['CONTENT_TYPE' => $type]), [], [], [], []);

    try
    {
        $request->decodeJsonStrict();
        echo 'OK: ' . $request->getJsonList()->get('code') . "\n";
    }
    catch (ArgumentException | SystemException $exception)
    {
        echo get_class($exception) . "\n";
    }
}
```

Код выведет:

```text
Bitrix\Main\SystemException
Bitrix\Main\ArgumentException
Bitrix\Main\SystemException
OK: kg
```

Исключение `ArgumentException` наследует `SystemException`, поэтому блок `catch (SystemException $exception)` перехватит оба исключения.

## Смотрите также

- [HttpRequest::decodeJson](decode-json.md)
- [HttpRequest::isJson](is-json.md)
- [HttpRequest::getJsonList](get-json-list.md)
