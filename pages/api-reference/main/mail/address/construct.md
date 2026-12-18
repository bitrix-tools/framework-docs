---
title: Создать объект адреса Address::__construct
description: Конструктор Address создает объект адреса и разбирает строку «Имя <email>» или «email». Опция checkingPunycode включает повторную проверку домена в Punycode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Address::__construct` создает объект адреса и разбирает строку методом [set](set.md). Второй аргумент задает опции разбора.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function __construct($address = null, $options = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| address | `string`, `null` | Задает строку адреса в виде `Имя <email>` или `email`. Значение по умолчанию — `null`, тогда объект создается без имени и адреса |
| options | `array` | Задает опции разбора. Ключ `checkingPunycode` включает повторную проверку адреса по домену в Punycode, по умолчанию проверка выключена |

## Особенности

Конструктор читает опцию через `array_key_exists`, поэтому значение `['checkingPunycode' => false]` тоже задает настройку и явно выключает повторную проверку.

Строку конструктор разбирает, только если она непустая. Значение `null`, пустая строка и строка `'0'` оставляют объект без имени и адреса.

## Примеры

**Пример.** Код создает объект с адресом и опцией, затем пустой объект:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = new Address('Отдел продаж <sales@example.ru>', ['checkingPunycode' => true]);

var_dump($address->getEmail());
var_dump($address->validate());

$emptyAddress = new Address();

var_dump($emptyAddress->getEmail());
var_dump($emptyAddress->validate());
```

Код выведет:

```text
string(16) "sales@example.ru"
bool(true)
NULL
bool(false)
```

## Смотрите также

- [Address::set](set.md)
- [Address::setCheckingPunycode](set-checking-punycode.md)
