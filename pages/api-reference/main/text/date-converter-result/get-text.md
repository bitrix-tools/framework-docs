---
title: Получить найденный фрагмент DateConverterResult::getText
description: Метод DateConverterResult::getText возвращает фрагмент исходного текста, по которому DateConverter::decode вычислил дату.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getText` возвращает фрагмент исходного текста, по которому метод `decode` вычислил дату. Фрагмент начинается с первого учтенного слова и заканчивается последним, слова между ними тоже входят во фрагмент. Уточнения и время, которые стоят далеко от слова дня, метод `decode` не учитывает, и во фрагмент они не входят. Метод [DateConverter::decode](../date-converter/decode.md) сохраняет регистр букв исходного текста.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getText()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает строку `string`. Если конструктор получил в параметре `matchParams` не массив, метод возвращает пустую строку.

## Примеры

**Пример.** Код выводит фрагмент, найденный в тексте:

```php
<?php
use Bitrix\Main\Text\DateConverter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$results = DateConverter::decode('Согласовать в начале следующей недели');

foreach ($results as $result)
{
    echo $result->getText();
}
```

Код выведет `начале следующей недели`.

## Смотрите также

- [DateConverterResult::getTextPosition](get-text-position.md)
- [DateConverterResult::getTextLength](get-text-length.md)
