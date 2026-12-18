---
title: Получить признак OAuth-авторизации Config::getIsOauth
description: Метод Config::getIsOauth возвращает признак OAuth-авторизации. По умолчанию признак выключен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getIsOauth` возвращает признак того, что сервер принимает OAuth-токен вместо пароля.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function getIsOauth(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если признак включен, и `false` в остальных случаях. Начальное значение — `false`.

## Особенности

Класс `Bitrix\Main\Mail\Smtp\OAuthConfigPreparer` при выключенном признаке возвращает конфигурацию без обновления токена. При включенном признаке он получает сохраненный токен по метаданным из свойства пароля.

## Примеры

**Пример.** Код выводит признак новой конфигурации и конфигурации с включенным признаком:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Config();
$filled = new Config(['isOauth' => true]);

var_dump($empty->getIsOauth());
var_dump($filled->getIsOauth());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [setIsOauth](set-is-oauth.md)
- [getPassword](get-password.md)
