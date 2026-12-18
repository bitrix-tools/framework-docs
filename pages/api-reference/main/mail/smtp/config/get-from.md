---
title: Получить адрес отправителя Config::getFrom
description: Метод Config::getFrom возвращает адрес отправителя или null, если адрес не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getFrom` возвращает адрес отправителя, который записали [setFrom](set-from.md) или конструктор.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getFrom()
```

## Возвращаемое значение

Метод возвращает значение свойства `from` или `null`, если адрес не задавали.

## Особенности

При отправке письма значение читает класс `Bitrix\Main\Mail\Smtp\Mailer`. Он подставляет адрес в заголовок `From` и в объект PHPMailer.

## Примеры

**Пример.** Код выводит адрес новой конфигурации и конфигурации с адресом:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['from' => 'demo@example.ru']);

var_dump($empty->getFrom());
echo $filled->getFrom(), PHP_EOL;
```

Код выведет:

```text
NULL
demo@example.ru
```

## Смотрите также

- [setFrom](set-from.md)
- [__construct](construct.md)
