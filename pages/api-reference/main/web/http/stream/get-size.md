---
title: Получить размер потока Stream::getSize
description: Метод Stream::getSize возвращает размер содержимого потока в байтах или null, если ресурса нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::getSize` возвращает размер содержимого потока в байтах.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function getSize(): ?int
```

## Возвращаемое значение

Метод возвращает целое число байт или `null`, если ресурса нет — например, после [close](close.md) или [detach](detach.md).

## Особенности

- Размер считается в байтах, а не в символах. Строка `Заказ №42 принят` из 16 символов занимает 29 байт: в UTF-8 буква кириллицы занимает два байта, а знак `№` — три.
- Размер метод берет из `fstat` по ресурсу, поэтому после [write](write.md) он равен числу записанных байт.
- Для потока без ресурса метод возвращает `null` и не обращается к ресурсу.

## Примеры

**Пример.** Код выводит размер до записи, после записи и после отсоединения ресурса:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
var_dump($stream->getSize());

$stream->write('Заказ №42 принят');
var_dump($stream->getSize());

$stream->detach();
var_dump($stream->getSize());
```

Код выведет:

```text
int(0)
int(29)
NULL
```

## Смотрите также

- [Stream::write](write.md)
- [Stream::tell](tell.md)
- [Stream::getMetadata](get-metadata.md)
