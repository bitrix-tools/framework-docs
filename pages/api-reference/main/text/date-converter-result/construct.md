---
title: Создать результат DateConverterResult::__construct
description: Конструктор DateConverterResult создает результат распознавания из даты, фрагмента текста, типа и разобранных слов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `DateConverterResult::__construct` создает результат распознавания даты. Объекты класса создает метод [DateConverter::decode](../date-converter/decode.md). Свой объект нужен, например, чтобы вернуть результат в том же виде из своего распознавателя.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
function __construct(\Bitrix\Main\Type\DateTime $date, $matchParams, $type = self::TYPE_UNKNOWN, $metrics = Array(), $metricModifier = Array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| date\* | `Bitrix\Main\Type\DateTime` | Задает дату ||
|| matchParams\* | `array`, `null` | Задает фрагмент текста массивом с ключами:

- `TEXT` — фрагмент,
- `POSITION` — позиция фрагмента в символах,
- `LENGTH` — длина фрагмента в символах.

Если в параметр передать не массив, фрагмент — пустая строка, а позиция и длина — `0` ||
|| type | `string` | Задает тип результата — константу `DateConverterResult::TYPE_*`. По умолчанию — `TYPE_UNKNOWN` ||
|| metrics | `array` | Задает описание слова, которое определяет день. По умолчанию — пустой массив ||
|| metricModifier | `array` | Задает описания слов, которые уточняют день и время. По умолчанию — пустой массив ||
|#

Типы параметров `matchParams`, `type`, `metrics` и `metricModifier` описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Примеры

**Пример.** Код создает результат для фрагмента «к пятнице» и выводит его тип:

```php
<?php
use Bitrix\Main\Text\DateConverterResult;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new DateConverterResult(
    new DateTime('11.12.2026 18:00:00', 'd.m.Y H:i:s'),
    ['TEXT' => 'к пятнице', 'POSITION' => 6, 'LENGTH' => 9],
    DateConverterResult::TYPE_DAYOFWEEK
);

echo $result->getType() . ': ' . $result->getText();
```

Код выведет `DAYOFWEEK: к пятнице`.

## Смотрите также

- [DateConverter::decode](../date-converter/decode.md)
- [DateConverterResult::getType](get-type.md)
