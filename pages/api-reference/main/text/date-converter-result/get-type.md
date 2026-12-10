---
title: Получить тип результата DateConverterResult::getType
description: Метод DateConverterResult::getType возвращает тип результата — по какому слову вычислен день, например RELATIVE для «завтра» или CALENDAR для даты цифрами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getType` возвращает тип результата. Тип показывает, по какому слову метод [DateConverter::decode](../date-converter/decode.md) вычислил день — относительно сегодняшнего дня, по дню недели или по дате цифрами.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getType()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает строку — значение одной из констант `DateConverterResult::TYPE_*`. Значения констант — в таблице на странице класса [DateConverterResult](index.md). Для результатов метода `DateConverter::decode` тип — `RELATIVE`, `DAYOFWEEK` или `CALENDAR`.

## Примеры

**Пример.** Код выводит тип результата для трех текстов:

```php
<?php
use Bitrix\Main\Text\DateConverter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['завтра днем', 'в среду в обед', '25.10.2027 в 15:30'] as $text)
{
    foreach (DateConverter::decode($text) as $result)
    {
        echo $text . ': ' . $result->getType() . PHP_EOL;
    }
}
```

Код выведет три строки:

```text
завтра днем: RELATIVE
в среду в обед: DAYOFWEEK
25.10.2027 в 15:30: CALENDAR
```

## Смотрите также

- [DateConverterResult::getMetrics](get-metrics.md)
- [DateConverter::decode](../date-converter/decode.md)
