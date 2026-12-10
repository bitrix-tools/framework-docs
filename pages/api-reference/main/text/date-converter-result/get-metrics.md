---
title: Получить слово, которое задает день DateConverterResult::getMetrics
description: Метод DateConverterResult::getMetrics возвращает массив с описанием слова, по которому DateConverter::decode вычислил день, — тип, позицию, длину и само слово.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getMetrics` возвращает описание слова, по которому метод [DateConverter::decode](../date-converter/decode.md) вычислил день. Например, для текста «завтра утром» это слово «завтра». Метод [getMetricModifier](get-metric-modifier.md) возвращает слова, которые уточняют день и время.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getMetrics()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает ассоциативный массив, который передан в конструктор. Для результатов метода `DateConverter::decode` массив содержит ключи:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит значение слова. Для типа `RELATIVE` — `DAYBEFOREYESTERDAY`, `YESTERDAY`, `TODAY`, `TOMORROW`, `DAYAFTERTOMORROW`, `WEEK`, `WEEKEND` или `MONTH`. Для типа `DAYOFWEEK` — день недели от `MONDAY` до `SUNDAY`. Для типа `CALENDAR` — формат даты `DDMMYYYY`, `DDMMYY` или `DDMM` ||
|| VALUE<br>`string` | Содержит дату в формате `Y-m-d`. Ключ есть только у даты цифрами ||
|| POSITION<br>`int` | Содержит позицию слова в тексте в символах ||
|| COUNT<br>`int` | Содержит длину слова в символах ||
|| MATCH<br>`string` | Содержит слово из текста ||
|#

## Примеры

**Пример.** Код выводит описание слова, которое задает день:

```php
<?php
use Bitrix\Main\Text\DateConverter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$results = DateConverter::decode('Сдать отчет завтра утром');

if (!empty($results))
{
    print_r($results[0]->getMetrics());
}
```

Код выведет:

```text
Array
(
    [TYPE] => TOMORROW
    [COUNT] => 6
    [POSITION] => 12
    [MATCH] => завтра
)
```

## Смотрите также

- [DateConverterResult::getMetricModifier](get-metric-modifier.md)
- [DateConverterResult::getType](get-type.md)
