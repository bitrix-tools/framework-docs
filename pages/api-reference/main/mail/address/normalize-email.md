---
title: Привести адрес к нижнему регистру Address::normalizeEmail
description: Метод Address::normalizeEmail возвращает адрес в нижнем регистре без пробелов по краям и не проверяет его.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::normalizeEmail` приводит адрес к единой форме, в которой адрес хранят и ищут. Форма одна для записи и поиска, поэтому оба сценария дают совпадение.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public static function normalizeEmail(?string $email): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string`, `null` | Задает адрес. Значение `null` метод принимает и превращает в пустую строку |

## Возвращаемое значение

Метод возвращает адрес в нижнем регистре без пробелов по краям. Для `null` метод возвращает пустую строку.

## Особенности

Метод меняет только регистр и пробелы по краям. Формат адреса он не проверяет, поэтому результат не говорит о том, что адрес допустим.

Метод [setEmail](set-email.md) применяет эту форму перед проверкой адреса.

## Примеры

**Пример.** Код приводит адрес с пробелами и заглавными буквами и проверяет значение `null`:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Address::normalizeEmail('  Sales@Example.RU  '));
var_dump(Address::normalizeEmail(null));
```

Код выведет:

```text
string(16) "sales@example.ru"
string(0) ""
```

## Смотрите также

- [Address::setEmail](set-email.md)
- [Address::getEmail](get-email.md)
