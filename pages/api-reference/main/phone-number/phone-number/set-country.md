---
title: Записать страну номера PhoneNumber::setCountry
description: Метод PhoneNumber::setCountry записывает двухбуквенный код страны номера. Метод не проверяет код и не меняет код страны и другие свойства.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setCountry` записывает двухбуквенный код страны номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setCountry($country)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| country\* | `string` | Задает двухбуквенный код страны, например `GB` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет код и не меняет телефонный код страны из [setCountryCode](set-country-code.md). По стране методы [Formatter::format](../formatter/format.md) и [Formatter::formatOriginal](../formatter/format-original.md) выбирают правила разделителей.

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

- [PhoneNumber::getCountry](get-country.md)
- [PhoneNumber::setCountryCode](set-country-code.md)
