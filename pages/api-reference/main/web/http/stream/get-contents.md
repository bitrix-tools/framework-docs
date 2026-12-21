---
title: Прочитать остаток потока Stream::getContents
description: Метод Stream::getContents читает все данные с текущей позиции до конца потока. Для нечитаемого потока возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::getContents` читает все данные с текущей позиции до конца потока.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function getContents(): string
```

## Возвращаемое значение

Метод возвращает прочитанную строку. В конце потока метод возвращает пустую строку. Если поток недоступен для чтения, метод тоже возвращает пустую строку и исключение не бросает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | Функция `stream_get_contents` завершилась ошибкой. Сообщение — `Error reading stream.` |

## Особенности

- Метод не перематывает поток: чтение идет с текущей позиции. Чтобы получить все содержимое, вызовите [rewind](rewind.md).
- Метод не обращается к ресурсу, если поток недоступен для чтения: сразу возвращает пустую строку. Признак чтения — на странице [isReadable](is-readable.md).
- После чтения позиция находится в конце потока, поэтому [eof](eof.md) возвращает `true`.

## Примеры

**Пример.** Код читает четыре байта, а затем остаток потока:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');
$stream->rewind();
$stream->read(4);

echo $stream->getContents();
```

Код выведет `каз №42 принят`.

## Смотрите также

- [Stream::read](read.md)
- [Stream::rewind](rewind.md)
- [Stream::isReadable](is-readable.md)
