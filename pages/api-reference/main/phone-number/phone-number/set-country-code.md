---
title: Записать телефонный код страны PhoneNumber::setCountryCode
description: Метод PhoneNumber::setCountryCode записывает телефонный код страны без знака +. Метод не проверяет код и не меняет страну.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setCountryCode` записывает телефонный код страны, например `44`.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setCountryCode($countryCode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| countryCode\* | `string` | Задает телефонный код страны без знака `+`, например `44` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет код и не меняет страну из [setCountry](set-country.md). Метод [Formatter::format](../formatter/format.md) ставит код страны в начало результата. Метод [Formatter::mask](../formatter/mask.md) по длине кода решает, сколько символов оставить открытыми в начале.

## Примеры

**Пример.** Код собирает объект номера из частей без разбора и выводит его в двух форматах:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\PhoneNumber;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = new PhoneNumber();
$number->setRawNumber('+44 20 0000 0000');
$number->setCountry('GB');
$number->setCountryCode('44');
$number->setNationalNumber('2000000000');
$number->setValid(true);

echo $number->format(Format::INTERNATIONAL) . PHP_EOL;
echo $number->format(Format::NATIONAL);
```

Код выведет:

```text
+44 20 0000 0000
020 0000 0000
```

## Смотрите также

- [PhoneNumber::getCountryCode](get-country-code.md)
- [PhoneNumber::setCountry](set-country.md)
