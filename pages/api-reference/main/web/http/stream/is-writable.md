---
title: Проверить запись в поток Stream::isWritable
description: Метод Stream::isWritable проверяет, можно ли писать в поток. Проверяется путь из метаданных, а не режим открытия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::isWritable` проверяет, можно ли писать в поток.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function isWritable(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если запись разрешена, и `false`, если нет. Для потока без ресурса метод возвращает `false`.

## Особенности

- Метод проверяет не режим открытия, а путь из метаданных ресурса, ключ `uri`, функцией `is_writable`. Из-за этого результат расходится с поведением записи.
- Для `php://temp` и `php://memory` метод возвращает `false`, хотя [write](write.md) в них работает: у этих потоков нет пути в файловой системе.
- Для файла, открытого только на чтение, метод возвращает `true`, но [write](write.md) бросает `\RuntimeException`. Проверять право записи надежнее по режиму открытия.

## Примеры

**Пример.** Код проверяет запись у временного потока и записывает в него данные:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
var_dump($stream->isWritable());

var_dump($stream->write('demo'));
```

Код выведет:

```text
bool(false)
int(4)
```

## Смотрите также

- [Stream::write](write.md)
- [Stream::isReadable](is-readable.md)
- [Stream::getMetadata](get-metadata.md)
