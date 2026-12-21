---
title: Получить копию ответа с другим кодом Response::withStatus
description: Метод Response::withStatus возвращает копию ответа с другим кодом и текстом состояния. Исходный объект не меняется.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::withStatus` возвращает копию ответа с другим кодом и текстом состояния. Исходный ответ не меняется.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Response`:

```php
public function withStatus(int $code, string $reasonPhrase = ''): ResponseInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `int` | Код состояния HTTP для копии |
| reasonPhrase | `string` | Текст состояния для копии. По умолчанию — `''`, тогда текст в копии пустой |

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Web\Http\Response` с кодом и текстом из параметров. Заголовки и тело копия получает от исходного ответа.

## Особенности

- Исходный ответ не меняется: после вызова его код и текст состояния прежние. Новый код есть только у копии, поэтому результат нужно сохранить в переменную.
- Копия получает копию коллекции заголовков и копию объекта тела. Поток при этом не копирует свой ресурс: копия и исходный ответ читают и пишут одно тело. Запись в тело копии видна в теле исходного ответа.
- Текст состояния не выводится из кода. Если второй аргумент не передан, текст в копии пустой, даже если код известен.
- Код и текст копия записывает в коллекцию заголовков методом [HttpHeaders::setStatus](../../http-headers/set-status.md).

## Примеры

**Пример.** Код получает копию с другим кодом и дописывает тело через копию:

```php
<?php
use Bitrix\Main\Web\Http\Response;
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = new Stream('php://temp', 'r+');
$body->write('Заказ №42 принят');

$response = new Response(200, [], $body);
$notFound = $response->withStatus(404, 'Not Found');
$notFound->getBody()->write('.');

echo $response->getStatusCode() . ' "' . $response->getReasonPhrase() . '"' . PHP_EOL;
echo $notFound->getStatusCode() . ' "' . $notFound->getReasonPhrase() . '"' . PHP_EOL;
echo $response->getBody();
```

Код выведет:

```text
200 ""
404 "Not Found"
Заказ №42 принят.
```

Точка, которую записали через тело копии, оказалась в теле исходного ответа.

## Смотрите также

- [Response::getStatusCode](get-status-code.md)
- [Response::getReasonPhrase](get-reason-phrase.md)
- [HttpHeaders::setStatus](../../http-headers/set-status.md)
