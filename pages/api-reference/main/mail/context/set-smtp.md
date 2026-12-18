---
title: Задать SMTP-конфигурацию Context::setSmtp
description: Метод Context::setSmtp записывает SMTP-конфигурацию для отправки письма и сбрасывает ранее выбранную конфигурацию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setSmtp` записывает SMTP-конфигурацию, по которой будет отправлено письмо. Конфигурацию создают объектом `Smtp\Config`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setSmtp(Smtp\Config $config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | [`Smtp\Config`](../smtp/config/index.md) | SMTP-конфигурация с хостом, портом, протоколом и учетными данными |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сбрасывает выбранную SMTP-конфигурацию, которую сохранил автоматический подбор отправителя. После `setSmtp` ядро берет параметры сервера из переданной конфигурации.

Функция `bxmail` отправляет письмо через SMTP, если конфигурация задана в контексте или включена в настройках сайта. Без конфигурации письмо уходит через `mail()` или `custom_mail()`.

## Примеры

**Пример.** Код задает SMTP-конфигурацию и выводит ее хост:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Smtp;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Smtp\Config())
    ->setHost('smtp.example.ru')
    ->setPort(465)
    ->setProtocol('smtps')
    ->setLogin('demo@example.ru')
    ->setPassword('demo-password')
    ->setFrom('demo@example.ru');

$context = (new Context())->setSmtp($config);

echo $context->getSmtp()->getHost() . PHP_EOL;
echo $context->getSmtp()->getPort() . PHP_EOL;
```

Код выведет:

```text
smtp.example.ru
465
```

## Смотрите также

- [Context::getSmtp](get-smtp.md)
- [Context](index.md)
