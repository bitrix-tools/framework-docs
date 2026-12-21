---
title: Скопировать поток в ресурс Stream::copyTo
description: Метод Stream::copyTo перематывает поток в начало и копирует все содержимое в ресурс PHP. Возвращает число скопированных байт или false при ошибке копирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::copyTo` перематывает поток в начало и копирует все содержимое в другой поток. Второй поток передают ресурсом PHP, а не объектом `Stream`.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function copyTo($stream)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream\* | `resource` | Ресурс PHP, в который копируются данные, например дескриптор файла или `php://temp` |

## Возвращаемое значение

Метод возвращает результат функции `stream_copy_to_stream` как есть: целое число скопированных байт или `false` при ошибке копирования. Пустой поток дает `0`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | Поток не поддерживает перемотку: перед копированием метод вызывает [rewind](rewind.md) |
| `\RuntimeException` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md) |
| `\TypeError` | Второй аргумент не ресурс PHP, например объект `Bitrix\Main\Web\Http\Stream` |

## Особенности

- Копирование всегда начинается с начала потока: метод перематывает его методом [rewind](rewind.md), даже если часть данных уже прочитана.
- После копирования позиция в исходном потоке находится в конце.
- В отличие от интерфейса `StreamInterface`, метод принимает ресурс PHP. Объект `Stream` в качестве второго аргумента не подходит: функция `stream_copy_to_stream` работает только с ресурсами.

## Примеры

**Пример.** Код читает четыре байта, а затем копирует поток целиком в другой поток:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new Stream('php://temp', 'r+');
$source->write('Заказ №42 принят');
$source->rewind();
$source->read(4);

$destination = fopen('php://temp', 'r+');

echo $source->copyTo($destination) . PHP_EOL;

rewind($destination);
echo stream_get_contents($destination);
```

Код выведет:

```text
29
Заказ №42 принят
```

## Смотрите также

- [Stream::read](read.md)
- [Stream::rewind](rewind.md)
- [Stream::getContents](get-contents.md)
