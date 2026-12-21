---
title: Получить текст состояния HTTP Response::getReasonPhrase
description: Метод Response::getReasonPhrase возвращает текст состояния ответа HTTP, например Not Found. По коду состояния текст не подставляется.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::getReasonPhrase` возвращает текст состояния ответа HTTP, например `Not Found`. Текст состояния задают конструктор и метод [withStatus](with-status.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Response`:

```php
public function getReasonPhrase(): string
```

## Возвращаемое значение

Метод возвращает строку из коллекции заголовков. Если текст не задан, метод возвращает пустую строку. Текст не подставляется по коду состояния: ответ, созданный как `new Response(404)`, вернет пустой текст.

## Особенности

- Код состояния текст не определяет. Стандартный текст, например `Not Found`, передают в конструкторе или в [withStatus](with-status.md) явно.
- Текст хранится в коллекции заголовков рядом с кодом. Его читает метод [HttpHeaders::getReasonPhrase](../../http-headers/get-reason-phrase.md).
- Метод возвращает текст как есть и не переводит его, поэтому для своего ответа можно указать любой текст.

## Примеры

**Пример.** Код выводит текст состояния для ответа с кодом и для ответа с тем же кодом и явным текстом:

```php
<?php
use Bitrix\Main\Web\Http\Response;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$plain = new Response(404);
$described = new Response(404, [], null, null, 'Not Found');

echo 'blank: "' . $plain->getReasonPhrase() . '"' . PHP_EOL;
echo 'typed: "' . $described->getReasonPhrase() . '"';
```

Код выведет:

```text
blank: ""
typed: "Not Found"
```

## Смотрите также

- [Response::getStatusCode](get-status-code.md)
- [Response::withStatus](with-status.md)
- [HttpHeaders::getReasonPhrase](../../http-headers/get-reason-phrase.md)
