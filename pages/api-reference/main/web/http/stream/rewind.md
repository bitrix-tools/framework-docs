---
title: Перемотать поток в начало Stream::rewind
description: Метод Stream::rewind перематывает поток в начало. Для неперематываемого потока бросает RuntimeException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::rewind` перематывает поток в начало, к позиции `0`.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function rewind(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md) |
| `\RuntimeException` | Поток не поддерживает перемотку. Сообщение — `Stream is not seekable.` |

## Особенности

- Метод вызывает [seek](seek.md) со смещением `0`, поэтому исключения у методов одинаковые.
- Метод перематывает поток перед чтением. Так же поступает приведение потока к строке.
- Для потока вывода, например `php://output`, метод бросает `\RuntimeException`.

## Примеры

**Пример.** Код читает поток до конца, перематывает его и читает снова:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');

$stream->getContents();
$stream->rewind();

var_dump($stream->tell());
echo $stream;
```

Код выведет:

```text
int(0)
Заказ №42 принят
```

## Смотрите также

- [Stream::seek](seek.md)
- [Stream::tell](tell.md)
- [Stream::getContents](get-contents.md)
