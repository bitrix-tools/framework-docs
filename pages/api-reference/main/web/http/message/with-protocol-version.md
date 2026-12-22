---
title: Задать версию протокола Message::withProtocolVersion
description: Метод Message::withProtocolVersion возвращает копию сообщения с новой версией протокола, а при той же версии — тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::withProtocolVersion` возвращает сообщение с другой версией протокола. Исходный объект не меняется.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function withProtocolVersion(string $version): MessageInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| version\* | `string` | Версия протокола, например `2.0` |

## Возвращаемое значение

Копия сообщения с новой версией. Если версия совпадает с текущей, метод возвращает **тот же** объект, а не копию.

## Особенности

- Копия получается клонированием: заголовки и тело у копии свои объекты, но ресурс потока тела общий.
- Версия записывается в коллекцию заголовков копии, поэтому [getProtocolVersion](get-protocol-version.md) у оригинала возвращает прежнее значение.

## Примеры

**Пример.** Код сравнивает объекты при той же и при новой версии:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message();

$same = $message->withProtocolVersion('1.1');
$http2 = $message->withProtocolVersion('2.0');

echo 'С той же версией: ', $same === $message ? 'тот же объект' : 'копия', PHP_EOL;
echo 'С новой версией: ', $http2 === $message ? 'тот же объект' : 'копия', PHP_EOL;
echo 'Версия копии: ', $http2->getProtocolVersion(), PHP_EOL;
echo 'Версия оригинала: ', $message->getProtocolVersion(), PHP_EOL;
```

Код выведет:

```text
С той же версией: тот же объект
С новой версией: копия
Версия копии: 2.0
Версия оригинала: 1.1
```

## Смотрите также

- [Получить версию протокола Message::getProtocolVersion](get-protocol-version.md)
- [Копирование сообщения](index.md#copying)
