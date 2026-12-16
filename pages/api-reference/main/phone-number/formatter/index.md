---
title: Formatter — вывод телефонных номеров
description: Класс Bitrix\Main\PhoneNumber\Formatter возвращает разобранный телефонный номер строкой в формате E.164, международном или национальном формате, с цифрами исходной строки или со скрытыми звездочками цифрами.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\PhoneNumber`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Formatter` превращает объект [PhoneNumber](../phone-number/index.md) обратно в строку. Объект получают методом [Parser::parse](../parser/parse.md). Метод [format](format.md) приводит номер к одному из форматов класса `Bitrix\Main\PhoneNumber\Format`, например для хранения или звонка. Метод [formatOriginal](format-original.md) расставляет пробелы, дефисы и скобки по правилам страны и сохраняет цифры исходной строки. Метод [mask](mask.md) скрывает середину номера звездочками.

Метод [PhoneNumber::format](../phone-number/format.md) вызывает `format` или `formatOriginal` в зависимости от аргумента. Поэтому номер можно вывести и без обращения к классу `Formatter`. Все методы класса статические.

**Пример.** Код выводит один номер тремя способами:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Formatter;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('020 0000 0000', 'GB');

echo Formatter::format($number, Format::INTERNATIONAL) . PHP_EOL;
echo Formatter::formatOriginal($number) . PHP_EOL;
echo Formatter::mask($number);
```

Код выведет:

```text
+44 20 0000 0000
020 0000 0000
020*******000
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [format](format.md) | Возвращает номер строкой в формате E.164, международном или национальном формате | |
| [formatOriginal](format-original.md) | Расставляет разделители по правилам страны и сохраняет цифры исходной строки | |
| [mask](mask.md) | Заменяет звездочками середину номера | |

## Смотрите также

- [Parser](../parser/index.md)
- [PhoneNumber](../phone-number/index.md)
