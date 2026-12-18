---
title: Получить хост SMTP-сервера Config::getHost
description: Метод Config::getHost возвращает адрес SMTP-сервера или null, если хост не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getHost` возвращает адрес SMTP-сервера, который записали [setHost](set-host.md) или конструктор.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getHost()
```

## Возвращаемое значение

Метод возвращает значение свойства `host` или `null`, если хост не задавали.

## Особенности

При отправке письма значение читает класс `Bitrix\Main\Mail\Smtp\Mailer`. Без хоста он не готовит конфигурацию к отправке.

## Примеры

**Пример.** Код выводит хост новой конфигурации и конфигурации с хостом:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['host' => 'smtp.example.ru']);

var_dump($empty->getHost());
echo $filled->getHost(), PHP_EOL;
```

Код выведет:

```text
NULL
smtp.example.ru
```

## Смотрите также

- [setHost](set-host.md)
- [__construct](construct.md)
