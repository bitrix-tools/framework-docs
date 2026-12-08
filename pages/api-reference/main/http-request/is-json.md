---
title: Проверить, что тело запроса в формате JSON HttpRequest::isJson
description: Метод HttpRequest::isJson проверяет заголовок Content-Type и возвращает true для application/json и типов с суффиксом +json.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::isJson` проверяет по заголовку `Content-Type`, что клиент передал тело запроса в формате JSON. Тело запроса метод не читает.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function isJson(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если тип из заголовка `Content-Type` равен `application/json` или содержит `+json`, например `application/merge-patch+json`. Метод не учитывает регистр букв и параметры заголовка после `;`, например `charset=UTF-8`.

Если заголовка нет или тип другой, метод возвращает `false`.

## Примеры

**Пример.** Код проверяет заголовки нескольких запросов:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$types = ['application/json; charset=UTF-8', 'application/merge-patch+json', 'text/plain'];

foreach ($types as $type)
{
    $request = new HttpRequest(new Server(['CONTENT_TYPE' => $type]), [], [], [], []);
    echo $type . ': ' . ($request->isJson() ? 'yes' : 'no') . "\n";
}
```

Код выведет:

```text
application/json; charset=UTF-8: yes
application/merge-patch+json: yes
text/plain: no
```

## Смотрите также

- [HttpRequest::decodeJson](decode-json.md)
- [HttpRequest::getJsonList](get-json-list.md)
- [HttpHeaders::getContentType](../web/http-headers/get-content-type.md)
