---
title: Определить страну Parser::detectCountry
description: Статический метод Parser::detectCountry определяет страну по стране регистрации или региону Битрикс24, языку текущего запроса или IP-адресу посетителя и возвращает ее двухбуквенный код.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Parser::detectCountry` определяет страну для разбора номеров, когда в настройках главного модуля страна по умолчанию не задана. Метод [getDefaultCountry](get-default-country.md) вызывает его в этом случае.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public static function detectCountry()
```

## Возвращаемое значение

Метод возвращает двухбуквенный код страны заглавными буквами или пустую строку, если страну определить не удалось.

Метод проверяет источники по порядку и останавливается на первом, который дал страну:

1. Страна регистрации или регион Битрикс24, если установлен модуль `bitrix24`.
2. Язык текущего запроса.
3. IP-адрес посетителя.

## Примеры

**Пример.** Код выводит страну, которую определил метод:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Parser::detectCountry();
```

На сайте без модуля `bitrix24` с языком `ru` код выведет `RU`.

## Смотрите также

- [Parser::getDefaultCountry](get-default-country.md)
- [Parser::getUserDefaultCountry](get-user-default-country.md)
