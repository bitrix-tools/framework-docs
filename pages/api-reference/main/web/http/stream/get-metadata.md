---
title: Получить метаданные потока Stream::getMetadata
description: Метод Stream::getMetadata возвращает метаданные ресурса целиком или значение одного ключа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::getMetadata` возвращает метаданные ресурса, на котором построен поток.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function getMetadata(?string $key = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key | `string` или `null` | Имя ключа метаданных. По умолчанию — `null`, тогда метод возвращает весь массив |

## Возвращаемое значение

Метод возвращает массив метаданных, если ключ не задан, или значение ключа. Если ключа нет, метод возвращает `null`. Ключи, например, такие: `wrapper_type`, `stream_type`, `mode`, `unread_bytes`, `seekable`, `uri`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md). Метод не проверяет ресурс и передает в `stream_get_meta_data` значение `null` |

## Особенности

- Метод не проверяет наличие ресурса. Для закрытого или отсоединенного потока он завершается ошибкой `\TypeError`, а не бросает `\RuntimeException`.
- Значения `seekable`, `mode` и `uri` используют другие методы класса: [isSeekable](is-seekable.md), [isReadable](is-readable.md) и [isWritable](is-writable.md).
- Режим `mode` у `php://temp` и `php://memory` — `w+b`, путь `uri` — `php://temp` и `php://memory` соответственно.

## Примеры

**Пример.** Код выводит режим, путь и значение несуществующего ключа:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');

var_dump($stream->getMetadata('mode'));
var_dump($stream->getMetadata('uri'));
var_dump($stream->getMetadata('missing_key'));
```

Код выведет:

```text
string(3) "w+b"
string(10) "php://temp"
NULL
```

## Смотрите также

- [Stream::isSeekable](is-seekable.md)
- [Stream::isReadable](is-readable.md)
- [Stream::isWritable](is-writable.md)
