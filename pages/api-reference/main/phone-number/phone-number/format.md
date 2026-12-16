---
title: Вывести номер PhoneNumber::format
description: Метод PhoneNumber::format возвращает номер строкой в формате E.164, международном или национальном формате. Без аргументов метод сохраняет цифры исходной строки и расставляет разделители по правилам страны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::format` возвращает номер строкой. С аргументом `formatType` метод приводит номер к заданному формату через [Formatter::format](../formatter/format.md). Без аргументов метод сохраняет цифры исходной строки и расставляет разделители через [Formatter::formatOriginal](../formatter/format-original.md).

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function format($formatType = '', $forceNationalPrefix = false)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| formatType | `string` | Задает формат — константу класса `Bitrix\Main\PhoneNumber\Format`. Значения — в разделе [Форматы](#formats). По умолчанию — `''`, тогда метод сохраняет цифры исходной строки |
| forceNationalPrefix | `bool` | На результат не влияет. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Форматы {#formats}

| Константа | Значение | Результат |
| --- | --- | --- |
| `Format::E164` | `E.164` | Знак `+`, код страны и национальный номер без пробелов, например `+442000000000`. Добавочный номер в результат не входит |
| `Format::INTERNATIONAL` | `International` | Знак `+`, код страны и национальный номер с разделителями по правилам страны, например `+44 20 0000 0000`. Если для номера нет правила форматирования страны, метод возвращает знак `+`, код страны, пробел и национальный номер без разделителей |
| `Format::NATIONAL` | `National` | Номер с национальным префиксом и разделителями по правилам страны, например `020 0000 0000`. Если для номера нет правила форматирования страны, метод возвращает национальный номер без префикса и разделителей |

## Возвращаемое значение

Для валидного номера метод возвращает:

- без `formatType` — результат [Formatter::formatOriginal](../formatter/format-original.md). Метод сохраняет цифры, знак `+` и национальный префикс исходной строки,
- с `formatType` — результат [Formatter::format](../formatter/format.md) в заданном формате.

Для невалидного номера метод возвращает исходную строку из [getRawNumber](get-raw-number.md). Исключение — вызов без `formatType` для номера без знака `+`, у которого национальный номер после разбора из [getNationalNumber](get-national-number.md) содержит от трех до семи цифр без разделителей. Такой номер метод разбивает дефисами, например `12345` выводит как `1-23-45`. Добавочный номер метод выводит после разделителя и пробела, например `12345#6` — как `1-23-45# 6`.

## Примеры

**Пример.** Код выводит номер США без аргументов и в трех форматах:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+1 202 555 0000', 'US');

echo $number->format() . PHP_EOL;
echo $number->format(Format::E164) . PHP_EOL;
echo $number->format(Format::INTERNATIONAL) . PHP_EOL;
echo $number->format(Format::NATIONAL);
```

Код выведет:

```text
+1 202-555-0000
+12025550000
+1 202-555-0000
1 (202) 555-0000
```

**Пример.** Код выводит короткий невалидный номер без аргументов и в формате E.164:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('12345', 'GB');

echo $number->format() . PHP_EOL;
echo $number->format(Format::E164);
```

Код выведет:

```text
1-23-45
12345
```

## Смотрите также

- [Formatter::format](../formatter/format.md)
- [Formatter::formatOriginal](../formatter/format-original.md)
- [Parser::parse](../parser/parse.md)
