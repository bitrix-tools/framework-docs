---
title: Message — базовое HTTP-сообщение
description: Класс Bitrix\Main\Web\Http\Message хранит заголовки, тело и версию протокола HTTP-сообщения и реализует PSR-7 MessageInterface.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс хранит общие части HTTP-запроса и ответа: коллекцию заголовков, тело и версию протокола. От него наследуются [Request](../request/index.md) и [Response](../response/index.md), поэтому методы этой страницы работают и у наследников.

Сам `Message` создают редко: в прикладном коде обычно работают с запросом или ответом.

Класс реализует `Psr\Http\Message\MessageInterface`. Заголовки хранит [HttpHeaders](../../http-headers/index.md), тело — поток `StreamInterface`, например [Stream](../stream/index.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает сообщение с заголовками, телом и версией протокола | |
| [getProtocolVersion](get-protocol-version.md) | Возвращает версию протокола | |
| [withProtocolVersion](with-protocol-version.md) | Задает версию протокола в копии | |
| [getHeadersCollection](get-headers-collection.md) | Возвращает коллекцию заголовков | |
| [getHeaders](get-headers.md) | Возвращает все заголовки массивом | |
| [hasHeader](has-header.md) | Проверяет, есть ли заголовок | |
| [getHeader](get-header.md) | Возвращает значения заголовка | |
| [getHeaderLine](get-header-line.md) | Возвращает значения заголовка одной строкой | |
| [withHeader](with-header.md) | Заменяет заголовок в копии | |
| [withAddedHeader](with-added-header.md) | Добавляет значение заголовка в копии | |
| [withoutHeader](without-header.md) | Удаляет заголовок в копии | |
| [getBody](get-body.md) | Возвращает тело сообщения | |
| [withBody](with-body.md) | Заменяет тело в копии | |

## Копирование сообщения {#copying}

Методы `with...` не меняют исходное сообщение: они клонируют объект, меняют копию и возвращают ее. При копировании клонируются коллекция заголовков и объект тела.

Тело копируется как объект, но поток не копирует свой ресурс: копия и оригинал работают с одним ресурсом, и запись через одну копию видна в другой. Исключение — `withBody`: у копии будет переданное тело. Поэтому сообщения с общим телом нельзя считать независимыми.

- `withProtocolVersion` с текущей версией возвращает тот же объект, а не копию.
- Коллекция заголовков в копии своя: изменения в копии не меняют заголовки оригинала.

## Наследники {#implementations}

| Класс | Описание |
| --- | --- |
| [Request](../request/index.md) | HTTP-запрос: метод, адрес и сообщение |
| [Response](../response/index.md) | HTTP-ответ: код состояния, текст состояния и сообщение |

## Примеры

**Пример.** Код создает сообщение с заголовками, телом и версией протокола:

```php
<?php
use Bitrix\Main\Web\Http\Message;
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = new Stream('php://temp', 'r+');
$body->write('Заказ №42 принят');
$body->rewind();

$message = new Message(
    ['Content-Type' => 'application/json', 'X-Demo' => ['one', 'two']],
    $body,
    '2.0'
);

echo 'Версия: ', $message->getProtocolVersion(), PHP_EOL;
echo 'Заголовки: ',
    json_encode($message->getHeaders(), JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES),
    PHP_EOL;
echo 'Тело: ', $message->getBody()->getContents(), PHP_EOL;
```

Код выведет:

```text
Версия: 2.0
Заголовки: {"Content-Type":["application/json"],"X-Demo":["one","two"]}
Тело: Заказ №42 принят
```

## Смотрите также

- [HttpHeaders — коллекция заголовков HTTP](../../http-headers/index.md)
- [Stream — поток HTTP-сообщения](../stream/index.md)
- [Request — HTTP-запрос](../request/index.md)
- [Response — HTTP-ответ](../response/index.md)
