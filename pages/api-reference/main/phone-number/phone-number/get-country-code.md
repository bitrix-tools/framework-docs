---
title: Получить телефонный код страны PhoneNumber::getCountryCode
description: Метод PhoneNumber::getCountryCode возвращает телефонный код страны без знака +, например 44.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getCountryCode` возвращает телефонный код страны без знака `+`, например `44` для Великобритании или `1` для США.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getCountryCode()
```

## Возвращаемое значение

Метод возвращает строку с телефонным кодом страны. Метод [Parser::parse](../parser/parse.md) записывает код и для номера в национальном формате — по стране из аргумента `defaultCountry` или из [Parser::getDefaultCountry](../parser/get-default-country.md).

Если номер не прошел проверку по общему шаблону номеров страны или разбор остановился раньше, метод возвращает `null`. Причины остановки разбора — на странице [Parser::parse](../parser/parse.md). Для невалидного номера код может быть заполнен, поэтому сначала проверьте номер методом [isValid](is-valid.md).

## Примеры

**Пример.** Код собирает номер в формате E.164 из кода страны и национального номера:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('020 0000 0000', 'GB');

if ($number->isValid())
{
    echo '+' . $number->getCountryCode() . $number->getNationalNumber();
}
```

Код выведет `+442000000000`. Такую же строку возвращает метод [format](format.md) с аргументом `Format::E164`.

## Смотрите также

- [PhoneNumber::getCountry](get-country.md)
- [PhoneNumber::setCountryCode](set-country-code.md)
