---
title: Привести заголовки после распаковки тела Response::adjustHeaders
description: Метод Response::adjustHeaders удаляет заголовки Content-Encoding и Transfer-Encoding и заменяет Content-Length после того, как тело ответа распаковано и собрано из частей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::adjustHeaders` приводит заголовки ответа в соответствие с телом, которое уже распаковано и собрано из частей. Метод вызывают обработчики [HttpClient](../../http-client/index.md) после того, как тело получено целиком: `Curl/Handler.php`, `Curl/Queue.php` и `Socket/Handler.php`.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Response`:

```php
public function adjustHeaders(): void
```

## Возвращаемое значение

Метод ничего не возвращает. Он меняет заголовки самого ответа, а не копии.

## Особенности

- Метод работает с распаковкой `gzip`: если значение `Content-Encoding` равно `gzip`, он удаляет этот заголовок. Регистр значения не важен. Значение `deflate` метод не обрабатывает.
- Если у ответа был `Content-Length`, для `gzip` метод заменяет его размером тела. Размер берет из тела ответа. Когда размер тела неизвестен, заголовок `Content-Length` удаляется.
- Заголовок `Transfer-Encoding` со значением `chunked` метод удаляет: тело к этому моменту уже собрано из частей. Другое значение, например `identity`, остается.
- Заголовки меняются в коллекции этого ответа. Метод вызывают один раз, после сборки тела. Прикладному коду он нужен редко, например в своем сборщике ответа через [HttpClient::setResponseBuilder](../../http-client/set-response-builder.md).

## Примеры

**Пример.** Код создает ответ со сжатым телом и выводит заголовки до и после вызова:

```php
<?php
use Bitrix\Main\Web\Http\Response;
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = new Stream('php://temp', 'r+');
$body->write('Заказ №42 принят');

$response = new Response(200, [
    'Content-Encoding' => 'gzip',
    'Content-Length' => '100',
    'Transfer-Encoding' => 'chunked',
], $body);

echo 'before: ' . $response->getHeaderLine('Content-Encoding')
    . ' ' . $response->getHeaderLine('Content-Length')
    . ' ' . $response->getHeaderLine('Transfer-Encoding') . PHP_EOL;

$response->adjustHeaders();

echo 'after: "' . $response->getHeaderLine('Content-Encoding')
    . '" ' . $response->getHeaderLine('Content-Length')
    . ' "' . $response->getHeaderLine('Transfer-Encoding') . '"';
```

Код выведет:

```text
before: gzip 100 chunked
after: "" 29 ""
```

Длина тела — 29 байт, а не 16 символов: в UTF-8 каждая буква кириллицы занимает два байта, а знак `№` — три.

## Смотрите также

- [HttpClient::setResponseBuilder](../../http-client/set-response-builder.md)
- [HttpHeaders](../../http-headers/index.md)
- [Stream](../stream/index.md)
