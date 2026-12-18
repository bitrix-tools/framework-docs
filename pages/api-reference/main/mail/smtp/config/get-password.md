---
title: Получить пароль Config::getPassword
description: Метод Config::getPassword возвращает пароль или метаданные OAuth-токена, которые записали в конфигурацию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getPassword` возвращает пароль, который записали [setPassword](set-password.md) или конструктор. При OAuth-авторизации в значении лежат метаданные токена, а не пароль.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getPassword()
```

## Возвращаемое значение

Метод возвращает значение свойства `password` или `null`, если пароль не задавали.

## Особенности

При отправке письма значение читает класс `Bitrix\Main\Mail\Smtp\Mailer`, при проверке подключения — класс `Bitrix\Mail\Smtp`.

Метаданные OAuth-токена разбирает класс `Bitrix\Main\Mail\Smtp\OAuthConfigPreparer`. По ним он получает сохраненный токен и подставляет его в конфигурацию.

## Примеры

**Пример.** Код выводит пароль новой конфигурации и конфигурации с паролем:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['password' => 'demo-password']);

var_dump($empty->getPassword());
echo $filled->getPassword(), PHP_EOL;
```

Код выведет:

```text
NULL
demo-password
```

## Смотрите также

- [setPassword](set-password.md)
- [getIsOauth](get-is-oauth.md)
