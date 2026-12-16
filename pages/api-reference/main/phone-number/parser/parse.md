---
title: Разобрать телефонный номер Parser::parse
description: Метод Parser::parse разбирает строку с телефонным номером и возвращает объект PhoneNumber. Для номера, который не удалось разобрать, метод возвращает объект с признаком isValid, равным false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::parse` разбирает строку с телефонным номером и возвращает объект [PhoneNumber](../phone-number/index.md). Объект хранит исходную строку, страну, телефонный код страны, национальный номер, тип номера и добавочный номер.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public function parse($phoneNumber, $defaultCountry = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| phoneNumber\* | `string` | Задает строку с номером. Строка может содержать пробелы, скобки, дефисы, точки, косые черты и добавочный номер после знака `;` или `#`, например `+44 20 0000 0000#45` |
| defaultCountry | `string` | Задает двухбуквенный код страны, по которой метод разбирает номер без знака `+`, например `GB`. Метод записывает код в объект номера в том регистре, в каком его передали. По умолчанию — `''`, тогда метод берет страну из [getDefaultCountry](get-default-country.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод всегда возвращает объект `Bitrix\Main\PhoneNumber\PhoneNumber` и сохраняет в нем исходную строку. Проверьте результат методом [PhoneNumber::isValid](../phone-number/is-valid.md).

Если номер разобран, объект содержит:

- страну и телефонный код страны — [getCountry](../phone-number/get-country.md) и [getCountryCode](../phone-number/get-country-code.md),
- национальный номер без кода страны и национального префикса — [getNationalNumber](../phone-number/get-national-number.md),
- тип номера — [getNumberType](../phone-number/get-number-type.md),
- признаки международного формата и знака `+` — [isInternational](../phone-number/is-international.md) и [hasPlus](../phone-number/has-plus.md),
- национальный префикс — [getNationalPrefix](../phone-number/get-national-prefix.md),
- добавочный номер и его разделитель — [getExtension](../phone-number/get-extension.md) и [getExtensionSeparator](../phone-number/get-extension-separator.md).

Метод возвращает объект с `isValid() === false`, если:

- строка короче двух символов или содержит знаки, которых не бывает в номере, например буквы, как в `ext.`, или знак `*`,
- строка длиннее 250 символов,
- номер начинается со знака `+`, а код страны после него неизвестен,
- номер записан без знака `+`, а страна из `defaultCountry` или из [getDefaultCountry](get-default-country.md) пуста или неизвестна,
- номер не подходит под правила нумерации страны.

У невалидного номера метод может заполнить часть свойств, например страну или национальный номер с исходными пробелами и скобками. Для такого номера используйте только [getRawNumber](../phone-number/get-raw-number.md).

## Особенности

- Если номер начинается со знака `+`, метод берет страну из кода после знака и не учитывает аргумент `defaultCountry`. Если один код принадлежит нескольким странам, например код `1`, метод выбирает страну по самому номеру.
- Номер без знака `+`, который начинается с кода страны из `defaultCountry`, метод разбирает как международный, только если все цифры номера не подходят под общий шаблон номеров страны, а цифры после кода страны подходят. Например, строка `442000000000` с аргументом `GB` дает валидный номер, у которого [isInternational](../phone-number/is-international.md) возвращает `true`, а [hasPlus](../phone-number/has-plus.md) — `false`.
- Если аргумент `defaultCountry` пуст, метод вызывает [getDefaultCountry](get-default-country.md) даже для номера со знаком `+`. Если параметр *Страна по умолчанию* главного модуля не заполнен, `getDefaultCountry` определяет страну и записывает ее в параметр `phone_number_default_country`. Поэтому вызов `parse` без страны может изменить настройки главного модуля.

## Примеры

**Пример.** Код разбирает один номер в международном формате и в национальном формате с аргументом `GB`. В обоих случаях код выводит страну, национальный номер и тип номера:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000', '020 0000 0000'] as $rawNumber)
{
    $number = $parser->parse($rawNumber, 'GB');
    echo $number->getCountry() . ' '
        . $number->getNationalNumber() . ' '
        . $number->getNumberType() . PHP_EOL;
}
```

Код выведет:

```text
GB 2000000000 fixedLine
GB 2000000000 fixedLine
```

**Пример.** Код разбирает по британским правилам номер США в национальном формате и номер с буквами. Оба номера невалидны, и код выводит исходные строки:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['(202) 555-0000', '+44 20 0000 0000 ext. 45'] as $rawNumber)
{
    $number = $parser->parse($rawNumber, 'GB');
    if (!$number->isValid())
    {
        echo 'Invalid: ' . htmlspecialcharsbx($number->getRawNumber()) . PHP_EOL;
    }
}
```

Код выведет:

```text
Invalid: (202) 555-0000
Invalid: +44 20 0000 0000 ext. 45
```

Номер `(202) 555-0000` записан по правилам США, а метод разбирал его по правилам Великобритании.

## Смотрите также

- [PhoneNumber](../phone-number/index.md)
- [Parser::getDefaultCountry](get-default-country.md)
- [PhoneNumber::format](../phone-number/format.md)
