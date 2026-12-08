---
title: Получить тело запроса HttpRequest::getInput
description: Статический метод HttpRequest::getInput возвращает необработанное тело запроса из потока php://input.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 16.5.8

{% endnote %}

Статический метод `HttpRequest::getInput` возвращает тело запроса как есть, без разбора. Метод читает поток `php://input` функцией `file_get_contents`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public static function getInput()
```

## Возвращаемое значение

Метод возвращает строку с телом запроса. Если тела нет, например при запуске из консоли, метод возвращает пустую строку. Если поток прочитать не удалось, метод возвращает `false`.

## Особенности

Ядро само разбирает тело в формате JSON, данные возвращает метод [getJsonList](get-json-list.md). Метод `getInput` нужен для тела в другом формате, например XML или подписанного сообщения, которое проверяют по исходной строке.

Методы [decodeJson](decode-json.md) и [decodeJsonStrict](decode-json-strict.md) получают тело через `static::getInput()`. В наследнике класса метод можно переопределить, например чтобы подставить тело в тесте.

## Примеры

**Пример.** Код читает тело текущего запроса и выводит его длину:

```php
<?php
use Bitrix\Main\HttpRequest;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = HttpRequest::getInput();

echo $body === '' || $body === false ? 'No body' : 'Body length: ' . strlen($body);
```

Для запроса с телом `{"code":"kg"}` код выведет `Body length: 13`. При запуске из консоли код выведет `No body`.

## Смотрите также

- [HttpRequest::getJsonList](get-json-list.md)
- [HttpRequest::decodeJson](decode-json.md)
