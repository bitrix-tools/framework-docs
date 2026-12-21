---
title: Проверить конец потока Stream::eof
description: Метод Stream::eof проверяет, достигнут ли конец потока. Для потока без ресурса возвращает true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::eof` проверяет, достигнут ли конец потока.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function eof(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если позиция находится в конце потока, и `false`, если данные еще есть. Для потока без ресурса метод возвращает `true`.

## Особенности

- Признак конца ставится только после чтения до конца. Сразу после записи в конец потока метод возвращает `false`.
- Переход за конец потока методом [seek](seek.md) признак конца не ставит: после `seek(100)` в потоке из 29 байт метод вернет `false`, а [read](read.md) — пустую строку.

## Примеры

**Пример.** Код проверяет конец потока после записи, после чтения всего содержимого и после перемотки:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');
$stream->rewind();

var_dump($stream->eof());

$stream->getContents();
var_dump($stream->eof());

$stream->rewind();
var_dump($stream->eof());
```

Код выведет:

```text
bool(false)
bool(true)
bool(false)
```

## Смотрите также

- [Stream::getContents](get-contents.md)
- [Stream::rewind](rewind.md)
- [Stream::tell](tell.md)
