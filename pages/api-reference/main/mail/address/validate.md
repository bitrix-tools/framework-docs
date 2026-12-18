---
title: Проверить объект адреса Address::validate
description: Метод Address::validate возвращает true, если объект хранит почтовый адрес после разбора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::validate` проверяет, что объект хранит почтовый адрес. Вызывайте его после [set](set.md) или [setEmail](set-email.md), чтобы узнать, прошел адрес проверку.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function validate()
```

## Возвращаемое значение

Метод возвращает `true`, если в объекте сохранен адрес. Метод возвращает `false`, если адрес не задан или не прошел проверку.

## Особенности

Метод проверяет только наличие адреса и не повторяет проверку формата. Формат адреса проверяет [setEmail](set-email.md), поэтому `true` означает результат той проверки.

## Примеры

**Пример.** Код проверяет объект с верным адресом и объект с неверным адресом:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$validAddress = new Address('demo@example.ru');
var_dump($validAddress->validate());

$invalidAddress = (new Address())->setEmail('demo@@example.ru');
var_dump($invalidAddress->validate());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Address::isValid](is-valid.md)
- [Address::setEmail](set-email.md)
