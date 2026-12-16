---
title: PhoneNumber — разобранный телефонный номер
description: Класс Bitrix\Main\PhoneNumber\PhoneNumber хранит результат разбора телефонного номера — исходную строку, страну, телефонный код страны, национальный номер, тип номера, добавочный номер — и возвращает номер строкой в нужном формате.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\PhoneNumber`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объект `PhoneNumber` возвращает метод [Parser::parse](../parser/parse.md). Сначала проверьте номер методом [isValid](is-valid.md), затем читайте части номера геттерами или выводите номер методом [format](format.md).

Сеттеры записывают значение как есть. Они не проверяют его, не разбирают номер заново и не меняют связанные свойства. Ими собирают или меняют объект номера без разбора.

**Пример.** Код разбирает номер с добавочным номером и выводит его части:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000#45', 'GB');

if ($number->isValid())
{
    echo $number->getCountry() . PHP_EOL;
    echo $number->getCountryCode() . PHP_EOL;
    echo $number->getNationalNumber() . PHP_EOL;
    echo $number->getExtension() . PHP_EOL;
    echo $number->format();
}
```

Код выведет:

```text
GB
44
2000000000
45
+44 20 0000 0000# 45
```

## Методы класса {#methods}

Методы для вывода и проверки номера:

| Метод | Описание | С версии |
| --- | --- | --- |
| [format](format.md) | Возвращает номер строкой в заданном формате или с цифрами исходной строки | |
| [isValid](is-valid.md) | Проверяет, что номер разобран и валиден | |

Методы для чтения частей номера:

| Метод | Описание | С версии |
| --- | --- | --- |
| [getRawNumber](get-raw-number.md) | Возвращает исходную строку, которую получил парсер | |
| [getCountry](get-country.md) | Возвращает двухбуквенный код страны | |
| [getCountryCode](get-country-code.md) | Возвращает телефонный код страны | |
| [getNationalNumber](get-national-number.md) | Возвращает национальный номер без кода страны и национального префикса | |
| [getNumberType](get-number-type.md) | Возвращает тип номера, например стационарный или мобильный | |
| [hasExtension](has-extension.md) | Проверяет, есть ли у номера добавочный номер | |
| [getExtension](get-extension.md) | Возвращает добавочный номер | |
| [getExtensionSeparator](get-extension-separator.md) | Возвращает разделитель добавочного номера | |
| [isInternational](is-international.md) | Проверяет, записан ли номер в международном формате | |
| [getNationalPrefix](get-national-prefix.md) | Возвращает национальный префикс из исходной строки | |
| [hasPlus](has-plus.md) | Проверяет, начинался ли номер со знака `+` | |

Методы для записи свойств:

| Метод | Описание | С версии |
| --- | --- | --- |
| [setRawNumber](set-raw-number.md) | Записывает исходную строку | |
| [setCountry](set-country.md) | Записывает двухбуквенный код страны | |
| [setCountryCode](set-country-code.md) | Записывает телефонный код страны | |
| [setNationalNumber](set-national-number.md) | Записывает национальный номер | |
| [setNumberType](set-number-type.md) | Записывает тип номера | |
| [setValid](set-valid.md) | Записывает признак валидности | |
| [setExtension](set-extension.md) | Записывает добавочный номер | |
| [setExtensionSeparator](set-extension-separator.md) | Записывает разделитель добавочного номера | |
| [setInternational](set-international.md) | Записывает признак международного формата | |
| [setNationalPrefix](set-national-prefix.md) | Записывает национальный префикс | |
| [setHasPlus](set-has-plus.md) | Записывает признак знака `+` | |

## Смотрите также

- [Parser](../parser/index.md)
- [Formatter](../formatter/index.md)
