---
title: Разобрать тело запроса в формате JSON HttpRequest::decodeJson
description: Метод HttpRequest::decodeJson разбирает тело запроса в формате JSON и сохраняет данные для getJsonList, ошибки разбора пропускает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::decodeJson` читает тело запроса, разбирает его как JSON и сохраняет данные. После вызова данные возвращает метод [getJsonList](get-json-list.md). Метод не передает ошибки разбора в код.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function decodeJson(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Ядро вызывает метод для текущего запроса в начале работы, из `HttpApplication::start`. Вызывать его в коде приложения для текущего запроса не нужно.

Метод меняет данные, только если выполнены три условия:

- метод [isJson](is-json.md) возвращает `true`,
- тело запроса, которое возвращает [getInput](get-input.md), разбирается как JSON,
- результат разбора — объект или массив JSON.

Если условие не выполнено, данные `getJsonList` остаются прежними. Если все условия выполнены, метод заменяет данные целиком, в том числе данные, которые передали в конструктор.

Чтобы получить исключение при ошибке разбора, используйте метод [decodeJsonStrict](decode-json-strict.md).

## Примеры

**Пример.** Код разбирает корректное и поврежденное тело запроса. В консоли тела нет, поэтому код подменяет тело в наследнике класса. Метод `decodeJson` получает тело через `static::getInput()`, поэтому вызывает метод наследника:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoJsonRequest extends HttpRequest
{
    public static $body = '';

    public static function getInput()
    {
        return static::$body;
    }
}

$request = new DemoJsonRequest(new Server(['CONTENT_TYPE' => 'application/json']), [], [], [], []);

DemoJsonRequest::$body = '{"code":"kg"}';
$request->decodeJson();
echo $request->getJsonList()->get('code') . ' ';

DemoJsonRequest::$body = '{broken';
$request->decodeJson();
echo $request->getJsonList()->get('code');
```

Код выведет `kg kg`. Второй вызов не разобрал тело и оставил прежние данные.

## Смотрите также

- [HttpRequest::decodeJsonStrict](decode-json-strict.md)
- [HttpRequest::getJsonList](get-json-list.md)
- [Json::decode](../web/json/decode.md)
