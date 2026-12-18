---
title: Задать протокол подключения Config::setProtocol
description: Метод Config::setProtocol записывает протокол подключения к SMTP-серверу и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setProtocol` записывает протокол подключения к SMTP-серверу. От значения зависит, шифруется ли соединение сразу.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setProtocol($protocol)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| protocol\* | `string` | Протокол подключения: `smtps` для шифрования сразу или `smtp` для обычного соединения |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Значение `smtps` включает шифрование при подключении. Значение `smtp` оставляет соединение без шифрования, даже если порт равен `465`.

Если протокол не задан, шифрование включает порт `465`.

## Примеры

**Пример.** Код записывает протокол и выводит сохраненное значение:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setProtocol('smtps');

echo $config->getProtocol(), PHP_EOL;
```

Код выведет:

```text
smtps
```

## Смотрите также

- [getProtocol](get-protocol.md)
- [setPort](set-port.md)
