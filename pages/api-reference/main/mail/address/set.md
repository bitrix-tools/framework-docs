---
title: Разобрать строку адреса Address::set
description: Метод Address::set разбирает строку «Имя <email>» или «email» и заменяет имя и адрес объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::set` разбирает строку адреса и заменяет имя и адрес объекта. Строку с именем метод делит на имя и адрес, строку без угловых скобок считает адресом целиком.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function set($address)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| address\* | `string`, `null` | Задает строку адреса в виде `Имя <email>` или `email` |

## Возвращаемое значение

Метод возвращает объект `Address`, поэтому вызов можно продолжить другим методом.

## Особенности

Перед разбором метод сбрасывает имя и адрес объекта. Прежние значения не сохраняются, даже если новая строка не разобралась.

Неверный адрес метод сохраняет как `null` и не выбрасывает исключение. Проверить результат можно методами [validate](validate.md) и [getEmail](get-email.md).

## Примеры

**Пример.** Код разбирает строку с именем, затем адрес без имени, затем неверный адрес:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = new Address('Отдел продаж <sales@example.ru>');
echo $address->get() . PHP_EOL;

$address->set('sales@example.ru');
echo $address->get() . PHP_EOL;

$address->set('sales@@example.ru');
var_dump($address->getEmail());
var_dump($address->validate());
```

Код выведет:

```text
Отдел продаж <sales@example.ru>
<sales@example.ru>
NULL
bool(false)
```

## Смотрите также

- [Address::__construct](construct.md)
- [Address::setEmail](set-email.md)
