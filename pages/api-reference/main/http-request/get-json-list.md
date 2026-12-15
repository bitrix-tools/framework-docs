---
title: Получить данные JSON HttpRequest::getJsonList
description: Метод HttpRequest::getJsonList возвращает словарь ParameterDictionary с данными из тела запроса в формате JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getJsonList` возвращает данные, которые клиент передал в теле запроса в формате JSON. Методы [getPost](get-post.md) и `get` эти данные не читают.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getJsonList()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\ParameterDictionary`. Ключи словаря — ключи объекта JSON верхнего уровня, вложенные объекты становятся массивами.

Основные методы словаря:

- `get($name)` — возвращает значение или `null`,
- `toArray()` — возвращает данные массивом,
- `isEmpty()` — проверяет, что данных нет.

## Особенности

Ядро заполняет словарь в начале запроса. Когда код подключает `prolog_before.php`, метод `HttpApplication::start` вызывает [decodeJson](decode-json.md). Метод `decodeJson` разбирает тело, только если заголовок `Content-Type` равен `application/json` или содержит `+json`. Заголовок проверяет метод [isJson](is-json.md).

Словарь остается пустым в трех случаях:

- заголовок `Content-Type` другой, например `text/plain`,
- тело не удалось разобрать как JSON,
- тело содержит не объект и не массив, например число или строку.

Если код создает объект конструктором, данные для словаря передают шестым аргументом `$jsonData`. Без него словарь остается пустым, пока код не вызовет `decodeJson` или [decodeJsonStrict](decode-json-strict.md).

## Примеры

**Пример.** Код читает поле `code` из тела запроса в формате JSON:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();
$code = $request->getJsonList()->get('code');

echo is_string($code) ? htmlspecialcharsbx($code) : 'No code';
```

Для запроса с заголовком `Content-Type: application/json` и телом `{"code":"kg"}` код выведет `kg`. При запуске из консоли код выведет `No code`.

**Пример.** Код создает запрос с данными JSON и показывает, что метод `get` их не видит:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST', 'CONTENT_TYPE' => 'application/json']),
    [],
    [],
    [],
    [],
    ['code' => 'kg', 'sizes' => [1, 5]]
);

var_dump($request->getJsonList()->get('code'), $request->getJsonList()->get('sizes')[1], $request->get('code'));
```

Код выведет `string(2) "kg" int(5) NULL`.

## Смотрите также

- [HttpRequest::decodeJson](decode-json.md)
- [HttpRequest::isJson](is-json.md)
- [HttpRequest::getInput](get-input.md)
- [JsonPayload](../engine/json-payload/index.md)
