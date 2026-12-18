---
title: Проверить строку адреса Address::isValid
description: Метод Address::isValid проверяет строку адреса и возвращает true, если адрес разобран и прошел проверку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::isValid` проверяет строку адреса, не создавая объект в коде приложения. Метод создает объект класса `Address` с этой строкой и возвращает результат метода [validate](validate.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public static function isValid($address)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| address\* | `string` | Задает строку адреса в виде `Имя <email>` или `email` |

## Возвращаемое значение

Метод возвращает `true`, если объект разобрал строку и сохранил адрес. Метод возвращает `false`, если строка пустая или адрес не прошел проверку.

## Особенности

Метод создает объект через `new static`, поэтому наследник класса `Address` проверяет строку своим конструктором.

## Примеры

**Пример.** Код проверяет адрес, строку с именем и строку с двумя символами `@`:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Address::isValid('demo@example.ru'));
var_dump(Address::isValid('Отдел продаж <demo@example.ru>'));
var_dump(Address::isValid('demo@@example.ru'));
```

Код выведет:

```text
bool(true)
bool(true)
bool(false)
```

## Смотрите также

- [Address::validate](validate.md)
- [Address::setEmail](set-email.md)
