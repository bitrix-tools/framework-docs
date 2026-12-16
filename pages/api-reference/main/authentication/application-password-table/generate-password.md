---
title: Сгенерировать пароль приложения ApplicationPasswordTable::generatePassword
description: Метод ApplicationPasswordTable::generatePassword возвращает случайный пароль приложения из 16 строчных латинских букв.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ApplicationPasswordTable::generatePassword` возвращает новый случайный пароль приложения. Метод не сохраняет пароль. Чтобы сохранить его, передайте значение в поле `PASSWORD` метода `add`.

Сигнатура метода в классе `Bitrix\Main\Authentication\ApplicationPasswordTable`:

```php
public static function generatePassword()
```

## Возвращаемое значение

Метод возвращает строку `string` из 16 случайных строчных латинских букв от `a` до `z`.

Такую строку метод [isPassword](is-password.md) признает паролем приложения.

## Примеры

**Пример.** Код создает пароль приложения `demo_reports` для пользователя с идентификатором `1` и выводит пароль группами по четыре буквы:

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$password = ApplicationPasswordTable::generatePassword();

$result = ApplicationPasswordTable::add([
    'USER_ID' => 1,
    'APPLICATION_ID' => 'demo_reports',
    'PASSWORD' => $password,
    'DATE_CREATE' => new DateTime(),
]);

if ($result->isSuccess())
{
    echo implode(' ', str_split($password, 4));
}
```

Код выведет пароль, например:

```text
qkge wtkz yvqi umpy
```

Метод [isPassword](is-password.md) удаляет пробелы из значения. Метод [findPassword](find-password.md) тоже удаляет их, если в него передан сам пароль. Поэтому пользователь может ввести пароль группами.

## Смотрите также

- [ApplicationPasswordTable::isPassword](is-password.md)
- [ApplicationPasswordTable::findPassword](find-password.md)
