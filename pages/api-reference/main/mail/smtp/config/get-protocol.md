---
title: Получить протокол подключения Config::getProtocol
description: Метод Config::getProtocol возвращает протокол подключения к SMTP-серверу или null, если протокол не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getProtocol` возвращает протокол подключения, который записали [setProtocol](set-protocol.md) или конструктор.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getProtocol()
```

## Возвращаемое значение

Метод возвращает значение свойства `protocol` или `null`, если протокол не задавали.

## Особенности

Если протокол не задавали, при отправке письма ядро берет значение `smtp`. Шифрование в этом случае включает порт `465`.

## Примеры

**Пример.** Код выводит протокол новой конфигурации и конфигурации с протоколом:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['protocol' => 'smtps']);

var_dump($empty->getProtocol());
echo $filled->getProtocol(), PHP_EOL;
```

Код выведет:

```text
NULL
smtps
```

## Смотрите также

- [setProtocol](set-protocol.md)
- [__construct](construct.md)
