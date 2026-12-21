---
title: Получить позицию в потоке Stream::tell
description: Метод Stream::tell возвращает текущую позицию в потоке в байтах от начала.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::tell` возвращает текущую позицию в потоке.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function tell(): int
```

## Возвращаемое значение

Метод возвращает целое число — смещение в байтах от начала потока.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md) |
| `\RuntimeException` | Функция `ftell` не смогла определить позицию |

## Особенности

- Позиция считается в байтах. После записи строки `Заказ №42 принят` позиция равна 29, а не 16.
- Позицию меняют методы [read](read.md), [write](write.md), [seek](seek.md) и [rewind](rewind.md).

## Примеры

**Пример.** Код выводит позицию после записи и после перехода к четвертому байту:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');

echo $stream->tell() . PHP_EOL;

$stream->seek(4);
echo $stream->tell();
```

Код выведет:

```text
29
4
```

## Смотрите также

- [Stream::seek](seek.md)
- [Stream::rewind](rewind.md)
- [Stream::eof](eof.md)
