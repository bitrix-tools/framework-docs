---
title: Получить логин для авторизации Config::getLogin
description: Метод Config::getLogin возвращает логин для авторизации на SMTP-сервере или null, если логин не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getLogin` возвращает логин, который записали [setLogin](set-login.md) или конструктор.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getLogin()
```

## Возвращаемое значение

Метод возвращает значение свойства `login` или `null`, если логин не задавали.

## Особенности

При отправке письма и при проверке подключения значение читают классы `Bitrix\Main\Mail\Smtp\Mailer` и `Bitrix\Mail\Smtp`.

## Примеры

**Пример.** Код выводит логин новой конфигурации и конфигурации с логином:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['login' => 'demo@example.ru']);

var_dump($empty->getLogin());
echo $filled->getLogin(), PHP_EOL;
```

Код выведет:

```text
NULL
demo@example.ru
```

## Смотрите также

- [setLogin](set-login.md)
- [__construct](construct.md)
