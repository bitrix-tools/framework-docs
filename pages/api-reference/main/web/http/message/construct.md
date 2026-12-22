---
title: Создать сообщение Message::__construct
description: Конструктор Message принимает заголовки, тело и версию протокола и создает HTTP-сообщение с телом в потоке php://temp по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает HTTP-сообщение из готовых заголовков, тела и версии протокола.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function __construct(?array $headers = null, ?StreamInterface $body = null, ?string $version = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| headers | `array`<br>`null` | Заголовки в виде «имя => значение или массив значений». `null` — заголовков нет |
| body | `StreamInterface`<br>`null` | Тело сообщения. `null` — создается пустой поток `php://temp` в режиме `r+` |
| version | `string`<br>`null` | Версия протокола. `null` — остается значение по умолчанию `1.1` |

## Возвращаемое значение

Объект `Message`. Имя заголовка сохраняется в том виде, в каком передано, а поиск идет без учета регистра.

## Особенности

- Заголовки передаются в коллекцию [HttpHeaders](../../http-headers/index.md), которая проверяет имена и значения и бросает `InvalidArgumentException` на недопустимых.
- Версия записывается в коллекцию заголовков, поэтому [getProtocolVersion](get-protocol-version.md) читает ее оттуда.
- Пустое тело создается в памяти: поток `php://temp` хранит небольшие данные без файла на диске.
- Класс не абстрактный: сообщение можно создать напрямую, без наследника.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `InvalidArgumentException` | Имя или значение заголовка не проходит проверку коллекции заголовков |

## Примеры

**Пример.** Код создает сообщение с одним заголовком и сообщение с версией протокола:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => 'one']);

echo 'Версия: ', $message->getProtocolVersion(), PHP_EOL;
echo 'Заголовков: ', count($message->getHeaders()), PHP_EOL;
echo 'Тело: ', get_class($message->getBody()), PHP_EOL;

$withVersion = new Message(null, null, '2.0');

echo 'Версия из аргумента: ', $withVersion->getProtocolVersion(), PHP_EOL;
```

Код выведет:

```text
Версия: 1.1
Заголовков: 1
Тело: Bitrix\Main\Web\Http\Stream
Версия из аргумента: 2.0
```

## Смотрите также

- [Получить версию протокола Message::getProtocolVersion](get-protocol-version.md)
- [Получить тело Message::getBody](get-body.md)
- [HttpHeaders — коллекция заголовков HTTP](../../http-headers/index.md)
