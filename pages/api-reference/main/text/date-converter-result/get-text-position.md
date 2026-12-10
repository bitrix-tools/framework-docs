---
title: Получить позицию фрагмента DateConverterResult::getTextPosition
description: Метод DateConverterResult::getTextPosition возвращает позицию найденного фрагмента в исходном тексте в символах, считая с нуля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getTextPosition` возвращает позицию найденного фрагмента в исходном тексте. Метод считает позицию в символах, а не в байтах. Передавайте ее в функцию `mb_substr`, а не в `substr`.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getTextPosition()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает целое число `int` — позицию первого символа фрагмента, считая с нуля. Если конструктор получил в параметре `matchParams` не массив, метод возвращает `0`.

## Примеры

**Пример.** Код вырезает найденный фрагмент из названия задачи:

```php
<?php
use Bitrix\Main\Text\DateConverter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = 'Сдать отчет завтра утром';
$results = DateConverter::decode($title);

if (!empty($results))
{
    $position = $results[0]->getTextPosition();
    $length = $results[0]->getTextLength();

    echo trim(mb_substr($title, 0, $position) . mb_substr($title, $position + $length));
}
```

Код выведет `Сдать отчет`.

## Смотрите также

- [DateConverterResult::getTextLength](get-text-length.md)
- [DateConverterResult::getText](get-text.md)
