---
title: Записать национальный номер PhoneNumber::setNationalNumber
description: Метод PhoneNumber::setNationalNumber записывает национальный номер без кода страны и национального префикса. Метод не проверяет значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setNationalNumber` записывает национальный номер.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setNationalNumber($nationalNumber)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| nationalNumber\* | `string` | Задает национальный номер — цифры без кода страны и национального префикса, например `2000000000` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет номер и не меняет признак валидности. Из национального номера методы [Formatter::format](../formatter/format.md) и [Formatter::formatOriginal](../formatter/format-original.md) строят результат.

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

- [PhoneNumber::getNationalNumber](get-national-number.md)
- [PhoneNumber::setValid](set-valid.md)
