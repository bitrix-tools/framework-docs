---
title: Stream — поток PSR-7
description: Класс Bitrix\Main\Web\Http\Stream описывает поток PSR-7 поверх ресурса PHP. Такой поток служит телом запроса и ответа и передается в HttpClient.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Stream` описывает поток по стандарту PSR-7: он реализует интерфейс `Psr\Http\Message\StreamInterface` и работает поверх ресурса PHP. Поток служит телом [Request](../request/index.md) и [Response](../response/index.md). Объект потока принимают [HttpClient::query](../../http-client/query.md) в параметре `entityBody` и [HttpClient::setOutputStream](../../http-client/set-output-stream.md), когда тело ответа нужно записать в свой поток.

Обычно поток создают из `php://temp`: `new Stream('php://temp', 'r+')`. Пример есть на странице [Request](../request/index.md).

В ядре от класса наследуются потоки `DechunkStream`, `InflateStream`, `FormStream` и `MultipartStream`. Своих страниц у них нет.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает поток из ресурса, другого потока или адреса файла | |
| [close](close.md) | Закрывает поток и освобождает ресурс | |
| [detach](detach.md) | Отсоединяет ресурс от потока и возвращает его | |
| [getSize](get-size.md) | Возвращает размер содержимого в байтах | |
| [tell](tell.md) | Возвращает текущую позицию в потоке | |
| [eof](eof.md) | Проверяет, достигнут ли конец потока | |
| [isSeekable](is-seekable.md) | Проверяет, поддерживает ли поток перемотку | |
| [seek](seek.md) | Перемещает позицию в потоке | |
| [rewind](rewind.md) | Перематывает поток в начало | |
| [isWritable](is-writable.md) | Проверяет, можно ли писать в поток | |
| [write](write.md) | Записывает данные в поток | |
| [isReadable](is-readable.md) | Проверяет, можно ли читать из потока | |
| [read](read.md) | Читает заданное число байт | |
| [getContents](get-contents.md) | Читает остаток потока с текущей позиции | |
| [getMetadata](get-metadata.md) | Возвращает метаданные ресурса | |
| [copyTo](copy-to.md) | Копирует содержимое потока в ресурс PHP | |

## Приведение к строке {#to-string}

Метод `__toString` возвращает все содержимое потока. Если поток доступен для чтения, метод сначала перематывает его в начало методом [rewind](rewind.md), а затем читает остаток методом [getContents](get-contents.md). Когда перемотка или чтение бросают `\RuntimeException`, метод возвращает пустую строку. Для потока, недоступного для чтения, метод тоже возвращает пустую строку.

## Примеры

**Пример.** Код создает поток, записывает в него тело ответа и выводит размер и содержимое:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');

echo $stream->getSize() . PHP_EOL;
echo $stream;
```

Код выведет:

```text
29
Заказ №42 принят
```

Размер — 29 байт, а не 16: в UTF-8 буква кириллицы занимает два байта, а знак `№` — три.

## Смотрите также

- [Request — исходящий HTTP-запрос PSR-7](../request/index.md)
- [Response — ответ на исходящий HTTP-запрос PSR-7](../response/index.md)
- [HttpClient::query](../../http-client/query.md)
- [HttpClient::setOutputStream](../../http-client/set-output-stream.md)
