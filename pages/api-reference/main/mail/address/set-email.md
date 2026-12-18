---
title: Записать почтовый адрес Address::setEmail
description: Метод Address::setEmail приводит адрес к нижнему регистру, проверяет его и сохраняет. Неверный адрес метод сохраняет как null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::setEmail` записывает почтовый адрес. Перед записью метод приводит адрес к нижнему регистру и проверяет его.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function setEmail($email)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string`, `null` | Задает почтовый адрес. Метод обрезает пробелы по краям и приводит адрес к нижнему регистру |

## Возвращаемое значение

Метод возвращает объект `Address`, поэтому вызов можно продолжить другим методом.

## Особенности

Адрес проверяет функция `check_email` в строгом режиме. Неверный адрес метод сохраняет как `null` и не выбрасывает исключение, поэтому после вызова стоит проверить результат методом [validate](validate.md).

При включенной проверке домена в Punycode метод проверяет адрес еще раз по варианту в Punycode. Сохраняется исходная строка адреса.

## Примеры

**Пример.** Код записывает адрес с пробелами и заглавными буквами, затем неверный адрес:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = (new Address())->setEmail('  Sales@Example.RU  ');
var_dump($address->getEmail());

$address->setEmail('sales@@example.ru');
var_dump($address->getEmail());
var_dump($address->validate());
```

Код выведет:

```text
string(16) "sales@example.ru"
NULL
bool(false)
```

## Смотрите также

- [Address::getEmail](get-email.md)
- [Address::normalizeEmail](normalize-email.md)
