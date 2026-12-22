---
title: Получить коллекцию заголовков Message::getHeadersCollection
description: Метод Message::getHeadersCollection возвращает саму коллекцию HttpHeaders, а не копию, поэтому ее изменения меняют заголовки сообщения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getHeadersCollection` возвращает коллекцию заголовков сообщения.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function getHeadersCollection(): HttpHeaders
```

## Возвращаемое значение

Объект [HttpHeaders](../../http-headers/index.md). Это сама коллекция сообщения, а не ее копия.

## Особенности

- Изменения в возвращенной коллекции сразу меняют заголовки сообщения: отдельного сохранения не нужно.
- Коллекция дает методы, которых нет у `Message`: работу с cookie, типом содержимого, кодировкой, именем файла и статусом ответа.
- У копии сообщения своя коллекция: после `withHeader` и подобных методов коллекции оригинала и копии различаются.
- Метода нет в PSR-7: интерфейс `MessageInterface` его не описывает, это расширение Bitrix Framework.

## Примеры

**Пример.** Код получает коллекцию, сравнивает объекты и добавляет заголовок прямо в коллекцию:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => 'one']);
$collection = $message->getHeadersCollection();

echo 'Один и тот же объект: ',
    $collection === $message->getHeadersCollection() ? 'да' : 'нет',
    PHP_EOL;

$collection->add('X-Added', 'two');

echo 'Заголовок в сообщении: ', $message->getHeaderLine('X-Added'), PHP_EOL;
```

Код выведет:

```text
Один и тот же объект: да
Заголовок в сообщении: two
```

## Смотрите также

- [HttpHeaders — коллекция заголовков HTTP](../../http-headers/index.md)
- [Получить все заголовки Message::getHeaders](get-headers.md)
