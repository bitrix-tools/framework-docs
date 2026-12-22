---
title: Request — исходящий HTTP-запрос PSR-7
description: Класс Bitrix\Main\Web\Http\Request описывает исходящий HTTP-запрос по стандарту PSR-7 — метод, URI, цель запроса, заголовки и тело. Объект неизменяемый, методы with* возвращают копию.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Request` описывает запрос, который сайт отправляет внешнему сервису. Класс реализует интерфейс PSR-7 `Psr\Http\Message\RequestInterface`. Объект запроса передают в [HttpClient::sendRequest](../../http-client/send-request.md) или [sendAsyncRequest](../../http-client/send-async-request.md). Методы [get](../../http-client/get.md), [post](../../http-client/post.md) и [query](../../http-client/query.md) клиента создают такой объект сами.

Объект неизменяемый, как требует PSR-7. Методы `with*` не меняют запрос, а возвращают копию с новым значением. Результат нужно сохранить в переменную. Исключение — объекты, которые возвращают [getUri](get-uri.md), `getHeadersCollection` и `getBody`. Изменения в них меняют сам запрос.

Класс не описывает входящий запрос к сайту. Для него используйте [HttpRequest](../../../http-request/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getRequestTarget](get-request-target.md) | Возвращает цель запроса для стартовой строки HTTP | |
| [withRequestTarget](with-request-target.md) | Возвращает копию запроса с другой целью | |
| [getMethod](get-method.md) | Возвращает метод HTTP | |
| [withMethod](with-method.md) | Возвращает копию запроса с другим методом HTTP | |
| [getUri](get-uri.md) | Возвращает URI запроса | |
| [withUri](with-uri.md) | Возвращает копию запроса с другим URI | |

### Реализация методов базового класса

Класс наследует [Bitrix\Main\Web\Http\Message](../message/index.md).

| Метод | Особенность реализации |
| --- | --- |
| `__construct` | Принимает дополнительно метод HTTP и URI. Конструктор не проверяет метод HTTP и не меняет его регистр. Если в `headers` нет заголовка `Host`, а в URI есть хост, конструктор задает `Host` из хоста URI. Для схем `http` и `https` конструктор добавляет к хосту порт, если он не 80 и не 443 соответственно, например `example.ru:8080` |

Сигнатура конструктора:

```php
public function __construct(string $method, UriInterface $uri, ?array $headers = null, ?StreamInterface $body = null, ?string $version = null)
```

Параметр `headers` принимает массив вида `['Accept' => 'application/json']`. Если тело не передано, конструктор создает пустой поток `php://temp`. Версия протокола по умолчанию — `1.1`.


### Унаследованные методы

Методы [getProtocolVersion](../message/get-protocol-version.md), [withProtocolVersion](../message/with-protocol-version.md), [getHeaders](../message/get-headers.md), [hasHeader](../message/has-header.md), [getHeader](../message/get-header.md), [getHeaderLine](../message/get-header-line.md), [withHeader](../message/with-header.md), [withAddedHeader](../message/with-added-header.md), [withoutHeader](../message/without-header.md), [getBody](../message/get-body.md) и [withBody](../message/with-body.md) работают как в PSR-7 `MessageInterface`. Имена заголовков не зависят от регистра. Метод [getHeadersCollection](../message/get-headers-collection.md) возвращает объект [HttpHeaders](../../http-headers/index.md) с заголовками этого запроса, а не копию. Изменения в нем меняют заголовки запроса.

## Примеры

**Пример.** Код создает запрос JSON и выводит его стартовую строку и заголовок `Host`:

```php
<?php
use Bitrix\Main\Web\Http\Method;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\Stream;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = new Stream('php://temp', 'r+');
$body->write('{"name":"Заказ"}');

$request = new Request(
    Method::POST,
    new Uri('https://example.ru:8443/api/orders/'),
    ['Content-Type' => 'application/json'],
    $body
);

echo $request->getMethod() . ' ' . $request->getRequestTarget() . PHP_EOL;
echo $request->getHeaderLine('Host');
```

Код выведет `POST /api/orders/` и `example.ru:8443`. Отправить такой запрос можно методом [HttpClient::sendRequest](../../http-client/send-request.md).

## Смотрите также

- [HttpClient::sendRequest](../../http-client/send-request.md)
- [Uri](../../uri/index.md)
- [HttpHeaders](../../http-headers/index.md)
