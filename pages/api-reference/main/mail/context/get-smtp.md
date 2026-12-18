---
title: Получить SMTP-конфигурацию Context::getSmtp
description: Метод Context::getSmtp возвращает SMTP-конфигурацию отправки или null, если конфигурацию не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getSmtp` возвращает SMTP-конфигурацию, по которой отправляют письмо. Если конфигурацию не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getSmtp()
```

## Возвращаемое значение

Метод возвращает объект [`Smtp\Config`](../smtp/config/index.md) или `null`. Значение берется из свойства `smtp`, которое записывает [setSmtp](set-smtp.md).

## Примеры

**Пример.** Код проверяет конфигурацию нового контекста, затем задает ее и выводит хост:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Smtp;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getSmtp());

$context->setSmtp((new Smtp\Config())->setHost('smtp.example.ru'));

echo $context->getSmtp()->getHost() . PHP_EOL;
```

Код выведет:

```text
NULL
smtp.example.ru
```

## Смотрите также

- [Context::setSmtp](set-smtp.md)
