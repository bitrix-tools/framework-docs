---
title: Задать логин для авторизации Config::setLogin
description: Метод Config::setLogin записывает логин для авторизации на SMTP-сервере и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setLogin` записывает логин, под которым письмо отправляют через SMTP-сервер.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setLogin($login)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| login\* | `string` | Логин для авторизации на сервере. Метод сохраняет значение как передали |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Логин нужен, когда сервер требует авторизацию. Класс `Bitrix\Main\Mail\Smtp\Mailer` без логина и с заданным паролем не готовит конфигурацию к отправке.

## Примеры

**Пример.** Код записывает логин и выводит сохраненное значение:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setLogin('demo@example.ru');

echo $config->getLogin(), PHP_EOL;
```

Код выведет:

```text
demo@example.ru
```

## Смотрите также

- [getLogin](get-login.md)
- [setPassword](set-password.md)
