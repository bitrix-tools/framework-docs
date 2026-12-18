---
title: Получить почтовый адрес Address::getEmail
description: Метод Address::getEmail возвращает сохраненный почтовый адрес в нижнем регистре или null, если адрес не прошел проверку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::getEmail` возвращает почтовый адрес без имени, в том виде, в каком объект его сохранил.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function getEmail()
```

## Возвращаемое значение

Метод возвращает адрес строкой в нижнем регистре, без пробелов по краям. Если адрес не разобран или не прошел проверку, метод возвращает `null`.

Строку с именем целиком возвращает метод [get](get.md).

## Особенности

Метод возвращает адрес без варианта в Punycode. Если объект проверял домен через [setCheckingPunycode](set-checking-punycode.md), сохранена исходная строка адреса.

## Примеры

**Пример.** Код получает адрес из строки с именем и из неверной строки:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = new Address('Отдел продаж <Sales@Example.ru>');
var_dump($address->getEmail());

$invalidAddress = new Address('sales@@example.ru');
var_dump($invalidAddress->getEmail());
```

Код выведет:

```text
string(16) "sales@example.ru"
NULL
```

## Смотрите также

- [Address::get](get.md)
- [Address::setEmail](set-email.md)
