---
title: Задать признак OAuth-авторизации Config::setIsOauth
description: Метод Config::setIsOauth записывает признак того, что в свойстве пароля лежат метаданные OAuth-токена, и приводит значение к логическому типу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setIsOauth` записывает признак OAuth-авторизации. Значение приводится к логическому типу, поэтому строка `'1'` сохраняется как `true`.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setIsOauth($isOauth): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isOauth\* | `bool` | Признак OAuth-авторизации. Метод приводит значение к `bool` |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Признак включается, когда сервер принимает токен вместо пароля. Класс `Bitrix\Main\Mail\Smtp\Mailer` при включенном признаке выбирает тип авторизации `XOAUTH2`.

Признак не заменяет метаданные токена. Значение в свойстве пароля задает [setPassword](set-password.md).

## Примеры

**Пример.** Код включает признак строкой и выключает его числом:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setIsOauth('1');
var_dump($config->getIsOauth());

$config->setIsOauth(0);
var_dump($config->getIsOauth());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [getIsOauth](get-is-oauth.md)
- [setPassword](set-password.md)
