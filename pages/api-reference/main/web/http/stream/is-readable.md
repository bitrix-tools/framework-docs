---
title: Проверить чтение из потока Stream::isReadable
description: Метод Stream::isReadable проверяет, можно ли читать из потока. Признак берется из режима открытия ресурса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::isReadable` проверяет, можно ли читать из потока.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function isReadable(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если из потока можно читать, и `false`, если нельзя. Для потока без ресурса метод возвращает `false`.

## Особенности

- Признак метод вычисляет по режиму открытия из метаданных ресурса, ключ `mode`: чтение доступно, если в режиме есть буква `r` или знак `+`.
- У `php://temp` и `php://memory` режим `w+b`, поэтому метод возвращает `true`: знак `+` разрешает и чтение, и запись.
- Для файла, открытого в режиме `a` или `w`, метод возвращает `false`. Метод [getContents](get-contents.md) для такого потока вернет пустую строку, а [read](read.md) бросит `\RuntimeException`.
- Приведение потока к строке для нечитаемого потока дает пустую строку.

## Примеры

**Пример.** Код проверяет чтение у временного потока и у файла, открытого только на запись:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_stream_readable.txt';

$temp = new Stream('php://temp', 'r+');
$onlyWrite = new Stream($file, 'w');

var_dump($temp->isReadable());
var_dump($onlyWrite->isReadable());
var_dump($onlyWrite->getContents());

$onlyWrite->close();
unlink($file);
```

Код выведет:

```text
bool(true)
bool(false)
string(0) ""
```

## Смотрите также

- [Stream::read](read.md)
- [Stream::getContents](get-contents.md)
- [Stream::isWritable](is-writable.md)
