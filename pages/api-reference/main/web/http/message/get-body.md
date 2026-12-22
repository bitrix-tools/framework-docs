---
title: Получить тело Message::getBody
description: Метод Message::getBody возвращает объект тела сообщения StreamInterface; у нового сообщения это поток php://temp.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getBody` возвращает тело сообщения.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function getBody(): StreamInterface
```

## Возвращаемое значение

Объект тела. Это тот же объект, который передали в конструктор или в [withBody](with-body.md), а без тела — поток `php://temp` в режиме `r+`.

## Особенности

- Метод возвращает сам объект тела, а не копию: чтение и запись через него меняют состояние потока сообщения.
- У копии сообщения тело — отдельный объект, но ресурс потока общий: запись через одну копию видна в другой.
- Позиция в потоке сохраняется между вызовами. Чтобы прочитать тело с начала, верните позицию методом `rewind` у потока.

## Примеры

**Пример.** Код передает тело в сообщение и читает его:

```php
<?php
use Bitrix\Main\Web\Http\Message;
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$body = new Stream('php://temp', 'r+');
$body->write('Заказ №42 принят');
$body->rewind();

$message = new Message([], $body);

echo 'Тот же объект тела: ', $message->getBody() === $body ? 'да' : 'нет', PHP_EOL;
echo 'Содержимое: ', $message->getBody()->getContents(), PHP_EOL;
echo 'Тело по умолчанию: ', get_class((new Message())->getBody()), PHP_EOL;
```

Код выведет:

```text
Тот же объект тела: да
Содержимое: Заказ №42 принят
Тело по умолчанию: Bitrix\Main\Web\Http\Stream
```

## Смотрите также

- [Stream — поток HTTP-сообщения](../stream/index.md)
- [Заменить тело Message::withBody](with-body.md)
- [Копирование сообщения](index.md#copying)
