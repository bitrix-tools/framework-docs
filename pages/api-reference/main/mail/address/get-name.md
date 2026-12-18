---
title: Получить имя Address::getName
description: Метод Address::getName возвращает имя из адреса и декодирует служебную запись эмодзи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::getName` возвращает имя, которое объект получил при разборе строки адреса.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function getName()
```

## Возвращаемое значение

Метод возвращает имя строкой. Если имя не задано, метод возвращает пустую строку.

## Особенности

Метод декодирует эмодзи через `Text\Emoji::decode`. Служебная запись вида `:f09f9880:` превращается обратно в эмодзи, если код соответствует эмодзи. Другую служебную запись метод возвращает как есть.

Имя метод возвращает без изменений, которые делает [setName](set-name.md) при записи, в том числе без обратной замены скобок.

## Примеры

**Пример.** Код получает имя со служебной записью эмодзи и имя у адреса без имени:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = new Address('Demo :f09f9880: <demo@example.ru>');
echo $address->getName() . PHP_EOL;

$emailOnlyAddress = new Address('demo@example.ru');
var_dump($emailOnlyAddress->getName());
```

Код выведет:

```text
Demo 😀
string(0) ""
```

## Смотрите также

- [Address::setName](set-name.md)
- [Address::get](get.md)
