---
title: Отсоединить ресурс Stream::detach
description: Метод Stream::detach отсоединяет ресурс от потока и возвращает его. После этого объект остается без ресурса, а ресурс нужно закрыть самому.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::detach` отсоединяет ресурс от объекта потока и возвращает этот ресурс.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function detach()
```

## Возвращаемое значение

Метод возвращает ресурс PHP или `null`, если ресурса уже нет. Повторный вызов возвращает `null`.

## Особенности

- Ресурс остается открытым: закрыть его нужно самому функцией `fclose`. Метод [close](close.md) делает это за вас.
- После отсоединения объект остается без ресурса, и его методы ведут себя как у закрытого потока: [getSize](get-size.md) возвращает `null`, [eof](eof.md) — `true`, [isReadable](is-readable.md) — `false`.
- Вернуть ресурс в тот же объект нельзя: нужен новый поток, созданный конструктором [Stream::__construct](construct.md).

## Примеры

**Пример.** Код отсоединяет ресурс и закрывает его вручную:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');

$resource = $stream->detach();
fclose($resource);

var_dump($stream->getSize());
var_dump($stream->detach());
```

Код выведет:

```text
NULL
NULL
```

## Смотрите также

- [Stream::close](close.md)
- [Stream::__construct](construct.md)
