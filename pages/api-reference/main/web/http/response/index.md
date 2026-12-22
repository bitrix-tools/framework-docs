---
title: Response — ответ на исходящий HTTP-запрос PSR-7
description: Класс Bitrix\Main\Web\Http\Response описывает ответ на исходящий HTTP-запрос по стандарту PSR-7 — код состояния, текст состояния, заголовки и тело. Объект неизменяемый, withStatus возвращает копию.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Response` описывает ответ, который внешний сервис вернул на запрос сайта. Класс реализует интерфейс PSR-7 `Psr\Http\Message\ResponseInterface`. Объект ответа создает сборщик `ResponseBuilder`, а возвращают его [HttpClient::sendRequest](../../http-client/send-request.md), [HttpClient::getResponse](../../http-client/get-response.md) и [HttpClient::wait](../../http-client/wait.md). Функция из [HttpClient::shouldFetchBody](../../http-client/should-fetch-body.md) получает такой ответ сразу после заголовков и решает, читать ли тело.

Объект неизменяемый, как требует PSR-7. Метод [withStatus](with-status.md) не меняет ответ, а возвращает копию с другим кодом. Результат нужно сохранить в переменную. Исключение — объекты, которые возвращают `getBody` и `getHeadersCollection`. Изменения в них меняют сам ответ.

Парный класс — [Request](../request/index.md): он описывает запрос, на который приходит ответ. Класс `Response` не путайте с [HttpResponse](../../../http-response/index.md) — этот класс формирует ответ сайта посетителю.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getStatusCode](get-status-code.md) | Возвращает код состояния HTTP | |
| [withStatus](with-status.md) | Возвращает копию ответа с другим кодом и текстом состояния | |
| [getReasonPhrase](get-reason-phrase.md) | Возвращает текст состояния HTTP | |
| [adjustHeaders](adjust-headers.md) | Приводит заголовки после распаковки и сборки тела | |

### Реализация методов базового класса {#implemented-methods}

Класс наследует [Bitrix\Main\Web\Http\Message](../message/index.md).

| Метод | Особенность реализации |
| --- | --- |
| `__construct` | Принимает код состояния и текст состояния и записывает их в коллекцию заголовков. Текст состояния не подставляется по коду: `new Response(404)` возвращает пустой текст |

Сигнатура конструктора:

```php
public function __construct(int $statusCode, ?array $headers = null, ?StreamInterface $body = null, ?string $version = null, string $reasonPhrase = '')
```

Параметр `headers` принимает массив вида `['Content-Type' => 'application/json']`. Если тело не передано, конструктор создает пустой поток `php://temp`. Версия протокола по умолчанию — `1.1`.

### Унаследованные методы {#inherited-methods}

Методы [getProtocolVersion](../message/get-protocol-version.md), [withProtocolVersion](../message/with-protocol-version.md), [getHeaders](../message/get-headers.md), [hasHeader](../message/has-header.md), [getHeader](../message/get-header.md), [getHeaderLine](../message/get-header-line.md), [withHeader](../message/with-header.md), [withAddedHeader](../message/with-added-header.md), [withoutHeader](../message/without-header.md), [getBody](../message/get-body.md) и [withBody](../message/with-body.md) работают как в PSR-7 `MessageInterface`. Имена заголовков не зависят от регистра. Метод [getHeadersCollection](../message/get-headers-collection.md) возвращает объект [HttpHeaders](../../http-headers/index.md) с заголовками этого ответа, а не копию. Изменения в нем меняют заголовки ответа.

## Примеры

**Пример.** Код создает ответ, получает копию с другим кодом и выводит код, текст состояния и тело обоих ответов:

```php
<?php
use Bitrix\Main\Web\Http\Response;
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = new Stream('php://temp', 'r+');
$body->write('{"status":"accepted"}');

$response = new Response(202, ['Content-Type' => 'application/json'], $body);
$conflict = $response->withStatus(409, 'Conflict');

echo $response->getStatusCode() . ' "' . $response->getReasonPhrase() . '"' . PHP_EOL;
echo $conflict->getStatusCode() . ' "' . $conflict->getReasonPhrase() . '"' . PHP_EOL;
echo $conflict->getBody();
```

Код выведет:

```text
202 ""
409 "Conflict"
{"status":"accepted"}
```

Копия и исходный ответ читают одно тело, поэтому у копии то же содержимое.

## Смотрите также

- [Request — исходящий HTTP-запрос PSR-7](../request/index.md)
- [HttpClient::sendRequest](../../http-client/send-request.md)
- [HttpClient::getResponse](../../http-client/get-response.md)
- [HttpHeaders](../../http-headers/index.md)
