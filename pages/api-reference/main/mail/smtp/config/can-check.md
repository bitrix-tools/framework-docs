---
title: Проверить доступность проверки SMTP методом Config::canCheck
description: Метод Config::canCheck сообщает, доступна ли проверка SMTP-подключения. Проверка работает при установленном модуле mail.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::canCheck` сообщает, доступна ли проверка SMTP-подключения. Проверку выполняет класс `Bitrix\Mail\Smtp` из модуля `mail`.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public static function canCheck()
```

## Возвращаемое значение

Метод возвращает `true`, если модуль `mail` установлен и класс `Bitrix\Mail\Smtp` доступен. В остальных случаях метод возвращает `false`.

## Особенности

Метод подключает модуль `mail`, поэтому его вызывают до [check](check.md) и [checkAuthOutcome](check-auth-outcome.md). Без модуля обе проверки не подключаются к серверу.

## Примеры

**Пример.** Код выводит, доступна ли проверка на установке:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Config::canCheck());
```

Например, при установленном модуле `mail`:

```text
bool(true)
```

## Смотрите также

- [check](check.md)
- [checkAuthOutcome](check-auth-outcome.md)
