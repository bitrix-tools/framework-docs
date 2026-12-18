---
title: Проверить домен почты Google Address::isGmail
description: Метод Address::isGmail возвращает true, если домен адреса совпадает с одним из доменов почты Google из константы класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::isGmail` проверяет, находится ли адрес в домене почты Google. Домены почты Google перечислены в константе `GMAIL_DOMAINS` класса `Address`.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public static function isGmail($address): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| address\* | `string`, `null` | Задает строку адреса в виде `Имя <email>` или `email` |

## Возвращаемое значение

Метод возвращает `true`, если объект сохранил адрес, а домен после последнего символа `@` совпадает с одним из доменов константы. Метод возвращает `false`, если адрес не разобран, строка пустая или домен другой.

## Особенности

Метод сравнивает домен со значениями константы с учетом регистра. Регистр не мешает проверке, потому что метод [setEmail](set-email.md) сохраняет адрес в нижнем регистре.

## Примеры

**Пример.** Код проверяет адрес в домене почты Google и адрес в другом домене:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Address::isGmail('demo@gmail.com'));
var_dump(Address::isGmail('demo@example.ru'));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Address::getEmail](get-email.md)
- [Address::isValid](is-valid.md)
