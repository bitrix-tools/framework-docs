---
title: Отформатировать номер с цифрами исходной строки Formatter::formatOriginal
description: Статический метод Formatter::formatOriginal расставляет пробелы, дефисы и скобки по правилам страны и сохраняет цифры, знак + и национальный префикс исходной строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Formatter::formatOriginal` расставляет в номере пробелы, дефисы и скобки по правилам страны. У отдельных стран в правилах есть также точка или косая черта. Цифры исходной строки метод не добавляет и не убирает. Метод [PhoneNumber::format](../phone-number/format.md) вызывает его, если формат не передан.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Formatter`:

```php
public static function formatOriginal(PhoneNumber $number)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| number\* | `Bitrix\Main\PhoneNumber\PhoneNumber` | Задает номер, который вернул метод [Parser::parse](../parser/parse.md) |

## Возвращаемое значение

Метод возвращает строку с номером:

- если исходная строка была в международном формате, метод ставит телефонный код страны перед национальным номером, а знак `+` — только если он был в исходной строке,
- если исходная строка была в национальном формате с национальным префиксом, например `0`, метод сохраняет префикс,
- если у номера есть добавочный номер, метод добавляет в конец разделитель, пробел и добавочный номер.

Метод возвращает исходную строку из [getRawNumber](../phone-number/get-raw-number.md), если:

- номер невалиден,
- для номера нет правила форматирования страны,
- цифры результата не совпадают с цифрами исходной строки.

## Примеры

**Пример.** Код форматирует три строки, записанные без разделителей:

```php
<?php
use Bitrix\Main\PhoneNumber\Formatter;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+12025550000', '442000000000', '02000000000'] as $rawNumber)
{
    echo Formatter::formatOriginal($parser->parse($rawNumber, 'GB')) . PHP_EOL;
}
```

Код выведет:

```text
+1 202-555-0000
44 20 0000 0000
020 0000 0000
```

Вторая строка записана без знака `+`, и метод не добавил его.

## Смотрите также

- [PhoneNumber::format](../phone-number/format.md)
- [Formatter::format](format.md)
