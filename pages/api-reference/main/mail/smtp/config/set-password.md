---
title: Задать пароль Config::setPassword
description: Метод Config::setPassword записывает пароль или метаданные OAuth-токена и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setPassword` записывает пароль для авторизации на SMTP-сервере. При OAuth-авторизации в этом же свойстве хранят метаданные токена.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setPassword($password)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| password\* | `string` | Пароль или метаданные OAuth-токена. Метод сохраняет значение как передали |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод сохраняет значение как передали и не шифрует его.

Пустая строка отключает авторизацию. Класс `Bitrix\Main\Mail\Smtp\Mailer` включает авторизацию, только если пароль не пустой.

## Примеры

**Пример.** Код записывает пароль и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$result = $config->setPassword('demo-password');

var_dump($result === $config);
echo $config->getPassword(), PHP_EOL;
```

Код выведет:

```text
bool(true)
demo-password
```

## Смотрите также

- [getPassword](get-password.md)
- [setIsOauth](set-is-oauth.md)
