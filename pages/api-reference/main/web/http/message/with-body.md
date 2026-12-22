---
title: Заменить тело Message::withBody
description: Метод Message::withBody возвращает копию сообщения с другим телом, тело оригинала остается прежним.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::withBody` возвращает копию сообщения с новым телом.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function withBody(StreamInterface $body): MessageInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| body\* | `StreamInterface` | Новое тело сообщения |

## Возвращаемое значение

Копия сообщения с новым телом. Тело оригинала не меняется.

## Особенности

- Метод заменяет тело у копии и не трогает тело оригинала: это разные объекты потоков.
- Переданный объект тела копия использует как есть, без копирования: дальнейшие записи в него видны в сообщении.
- Заголовки копии при этом свои: изменения заголовков в копии не затрагивают оригинал.

## Примеры

**Пример.** Код подменяет тело в копии и читает оба сообщения:

```php
<?php
use Bitrix\Main\Web\Http\Message;
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = new Stream('php://temp', 'r+');
$first->write('Заказ №42 принят');
$first->rewind();

$second = new Stream('php://temp', 'r+');
$second->write('Заказ №42 отправлен');
$second->rewind();

$message = new Message([], $first);
$other = $message->withBody($second);

echo 'Копия: ', $other->getBody()->getContents(), PHP_EOL;

$message->getBody()->rewind();
echo 'Оригинал: ', $message->getBody()->getContents(), PHP_EOL;
```

Код выведет:

```text
Копия: Заказ №42 отправлен
Оригинал: Заказ №42 принят
```

## Смотрите также

- [Получить тело Message::getBody](get-body.md)
- [Stream — поток HTTP-сообщения](../stream/index.md)
