---
title: Получить порт SMTP-сервера Config::getPort
description: Метод Config::getPort возвращает порт SMTP-сервера или null, если порт не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getPort` возвращает порт SMTP-сервера, который записали [setPort](set-port.md) или конструктор.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getPort()
```

## Возвращаемое значение

Метод возвращает целое число или `null`, если порт не задавали. Значение всегда имеет тип `int`, потому что [setPort](set-port.md) приводит его при записи.

## Особенности

Если порт не задавали, класс `Bitrix\Main\Mail\Smtp\Mailer` при отправке берет значение `465`.

## Примеры

**Пример.** Код выводит порт новой конфигурации и конфигурации с портом:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['port' => 465]);

var_dump($empty->getPort());
var_dump($filled->getPort());
```

Код выведет:

```text
NULL
int(465)
```

## Смотрите также

- [setPort](set-port.md)
- [__construct](construct.md)
