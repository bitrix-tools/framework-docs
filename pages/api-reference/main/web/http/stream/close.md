---
title: Закрыть поток Stream::close
description: Метод Stream::close закрывает поток и освобождает его ресурс. После закрытия объект остается без ресурса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::close` закрывает поток и освобождает ресурс.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function close(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод отсоединяет ресурс методом [detach](detach.md) и закрывает его функцией `fclose`. Если ресурса уже нет, метод ничего не делает: повторный вызов безопасен.
- Если ресурс общий с другим потоком, он закрывается и для второго потока. Методы второго потока после этого завершаются ошибкой `\TypeError`.
- После закрытия объект остается без ресурса. [getSize](get-size.md) возвращает `null`, [eof](eof.md) — `true`, [isSeekable](is-seekable.md), [isWritable](is-writable.md) и [isReadable](is-readable.md) — `false`, [getContents](get-contents.md) — пустую строку. Методы [tell](tell.md), [seek](seek.md), [write](write.md) и [read](read.md) бросают `\RuntimeException`.

## Примеры

**Пример.** Код закрывает поток и проверяет его состояние:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');
$stream->close();

var_dump($stream->getSize());
var_dump($stream->eof());
var_dump($stream->isReadable());
var_dump($stream->getContents());
```

Код выведет:

```text
NULL
bool(true)
bool(false)
string(0) ""
```

## Смотрите также

- [Stream::detach](detach.md)
- [Stream::getSize](get-size.md)
- [Stream::eof](eof.md)
