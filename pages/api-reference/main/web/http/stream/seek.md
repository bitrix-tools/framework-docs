---
title: Переместить позицию в потоке Stream::seek
description: Метод Stream::seek перемещает позицию в потоке на заданное смещение. Для неперематываемого потока бросает RuntimeException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::seek` перемещает позицию в потоке на заданное смещение. Дальнейшее чтение и запись идут с новой позиции.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function seek(int $offset, int $whence = SEEK_SET): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `int` | Смещение в байтах |
| whence | `int` | Точка отсчета смещения: `SEEK_SET` — от начала, `SEEK_CUR` — от текущей позиции, `SEEK_END` — от конца. По умолчанию — `SEEK_SET` |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md) |
| `\RuntimeException` | Поток не поддерживает перемотку. Сообщение — `Stream is not seekable.` |
| `\RuntimeException` | Функция `fseek` завершилась ошибкой |

## Особенности

- Смещение задается в байтах. Переход внутрь символа кириллицы разрешен: следующее [read](read.md) вернет обрывок символа.
- Переход за конец потока ошибкой не считается: позиция станет больше размера, а чтение вернет пустую строку. Подробнее — на странице [eof](eof.md).
- [rewind](rewind.md) вызывает этот метод со смещением `0`.

## Примеры

**Пример.** Код переходит к четвертому байту, а затем к пятому байту от конца:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');

$stream->seek(4);
echo $stream->tell() . PHP_EOL;

$stream->seek(-5, SEEK_END);
echo $stream->tell();
```

Код выведет:

```text
4
24
```

## Смотрите также

- [Stream::tell](tell.md)
- [Stream::rewind](rewind.md)
- [Stream::isSeekable](is-seekable.md)
