---
title: Проверить перемотку Stream::isSeekable
description: Метод Stream::isSeekable проверяет, поддерживает ли поток перемотку и переход к позиции. Для потока без ресурса возвращает false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::isSeekable` проверяет, поддерживает ли поток перемотку и переход к позиции.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function isSeekable(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если поток поддерживает перемотку, и `false`, если не поддерживает. Для потока без ресурса метод возвращает `false`.

## Особенности

- Признак метод берет из метаданных ресурса, ключ `seekable`. Подробнее — на странице [getMetadata](get-metadata.md).
- Файлы и `php://temp` перемотку поддерживают. Потоки вывода, например `php://output`, — нет: метод [seek](seek.md) для них бросает `\RuntimeException`.

## Примеры

**Пример.** Код проверяет перемотку у временного потока и у потока вывода:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$temp = new Stream('php://temp', 'r+');
$output = new Stream('php://output', 'w');

var_dump($temp->isSeekable());
var_dump($output->isSeekable());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Stream::seek](seek.md)
- [Stream::rewind](rewind.md)
- [Stream::getMetadata](get-metadata.md)
