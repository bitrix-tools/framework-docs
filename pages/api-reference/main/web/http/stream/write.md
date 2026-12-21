---
title: Записать данные в поток Stream::write
description: Метод Stream::write записывает строку в поток с текущей позиции и возвращает число записанных байт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::write` записывает строку в поток с текущей позиции.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function write(string $string): int
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| string\* | `string` | Данные для записи |

## Возвращаемое значение

Метод возвращает целое число — сколько байт записано. Для строки из 16 символов кириллицы это 29 байт.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md). Сообщение — `No resource available, cannot write.` |
| `\RuntimeException` | Функция `fwrite` завершилась ошибкой, например для файла, открытого только на чтение. Сообщение — `Error writing to stream.` |

## Особенности

- Метод пишет с текущей позиции и не перематывает поток. Чтобы дописать в конец, перейдите туда методом [seek](seek.md).
- После записи позиция сдвигается на число записанных байт, поэтому [tell](tell.md) показывает новую позицию.
- Метод не проверяет право записи заранее. Для потока, открытого на чтение, он бросает `\RuntimeException` от `fwrite`.
- Размер записанных данных в байтах, а не в символах: в UTF-8 буква кириллицы занимает два байта.

## Примеры

**Пример.** Код записывает тело ответа и выводит число байт и новую позицию:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');

var_dump($stream->write('Заказ №42 принят'));
var_dump($stream->tell());
```

Код выведет:

```text
int(29)
int(29)
```

## Смотрите также

- [Stream::read](read.md)
- [Stream::tell](tell.md)
- [Stream::isWritable](is-writable.md)
