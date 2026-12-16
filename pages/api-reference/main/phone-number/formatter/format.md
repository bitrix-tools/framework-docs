---
title: Вывести номер в заданном формате Formatter::format
description: Статический метод Formatter::format возвращает телефонный номер строкой в формате E.164, международном или национальном формате по константам класса Format. Для невалидного номера метод возвращает исходную строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Formatter::format` возвращает разобранный телефонный номер строкой в одном из форматов класса `Bitrix\Main\PhoneNumber\Format`. Метод [PhoneNumber::format](../phone-number/format.md) вызывает его, если формат передан.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Formatter`:

```php
public static function format(PhoneNumber $number, $formatType, $forceNationalPrefix = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| number\* | `Bitrix\Main\PhoneNumber\PhoneNumber` | Задает номер, который вернул метод [Parser::parse](../parser/parse.md) |
| formatType\* | `string` | Задает формат — константу класса `Bitrix\Main\PhoneNumber\Format`. Значения — в разделе [Форматы](#formats) |
| forceNationalPrefix | `bool` | На результат не влияет. По умолчанию — `false` |

Типы `formatType` и `forceNationalPrefix` описывают назначение аргументов. Сигнатура PHP объявляет тип только у `number`.

## Форматы {#formats}

| Константа | Значение | Результат |
| --- | --- | --- |
| `Format::E164` | `E.164` | Знак `+`, код страны и национальный номер без пробелов, например `+442000000000`. Добавочный номер в результат не входит |
| `Format::INTERNATIONAL` | `International` | Знак `+`, код страны и национальный номер с разделителями по правилам страны, например `+44 20 0000 0000`. Если для номера нет правила форматирования страны, метод возвращает знак `+`, код страны, пробел и национальный номер без разделителей |
| `Format::NATIONAL` | `National` | Номер с национальным префиксом и разделителями по правилам страны, например `020 0000 0000`. Если для номера нет правила форматирования страны, метод возвращает национальный номер без префикса и разделителей |

## Возвращаемое значение

Метод возвращает строку с номером в заданном формате.

Для форматов `INTERNATIONAL` и `NATIONAL` метод добавляет в конец разделитель, пробел и добавочный номер, если он есть, например `+44 20 0000 0000# 45`.

Метод возвращает исходную строку из [getRawNumber](../phone-number/get-raw-number.md), если:

- номер невалиден,
- значение `formatType` не совпадает ни с одной константой класса `Format`.

## Особенности

Если у страны нет национального префикса, результат в формате `NATIONAL` может начинаться с пробела, например у номеров Испании. Обрежьте его функцией `trim`.

## Примеры

**Пример.** Код выводит номер с добавочным номером во всех трех форматах:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Formatter;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000#45', 'GB');

foreach ([Format::E164, Format::INTERNATIONAL, Format::NATIONAL] as $formatType)
{
    echo $formatType . ': ' . Formatter::format($number, $formatType) . PHP_EOL;
}
```

Код выведет:

```text
E.164: +442000000000
International: +44 20 0000 0000# 45
National: 020 0000 0000# 45
```

## Смотрите также

- [PhoneNumber::format](../phone-number/format.md)
- [Formatter::formatOriginal](format-original.md)
- [Parser::parse](../parser/parse.md)
