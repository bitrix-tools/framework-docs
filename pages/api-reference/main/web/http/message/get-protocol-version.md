---
title: Получить версию протокола Message::getProtocolVersion
description: Метод Message::getProtocolVersion возвращает версию протокола HTTP из коллекции заголовков, по умолчанию 1.1.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getProtocolVersion` возвращает версию протокола HTTP, с которой работает сообщение.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function getProtocolVersion(): string
```

## Возвращаемое значение

Строка с версией протокола. Значение хранит коллекция заголовков [HttpHeaders](../../http-headers/index.md), по умолчанию — `1.1`.

## Особенности

- Метод только читает значение. Копию с другой версией возвращает [withProtocolVersion](with-protocol-version.md).
- Версию задает конструктор, разбор строки ответа или метод `setVersion` коллекции заголовков.

## Примеры

**Пример.** Код выводит версию по умолчанию и версию из конструктора:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message();

echo 'По умолчанию: ', $message->getProtocolVersion(), PHP_EOL;

$http2 = new Message(null, null, '2.0');

echo 'Из конструктора: ', $http2->getProtocolVersion(), PHP_EOL;
```

Код выведет:

```text
По умолчанию: 1.1
Из конструктора: 2.0
```

## Смотрите также

- [Задать версию протокола Message::withProtocolVersion](with-protocol-version.md)
- [Создать сообщение Message::__construct](construct.md)
