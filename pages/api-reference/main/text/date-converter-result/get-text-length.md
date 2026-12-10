---
title: Получить длину фрагмента DateConverterResult::getTextLength
description: Метод DateConverterResult::getTextLength возвращает длину найденного фрагмента текста в символах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getTextLength` возвращает длину найденного фрагмента в символах. Вместе с позицией из метода [getTextPosition](get-text-position.md) длина задает границы фрагмента в исходном тексте.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getTextLength()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает целое число `int`. Если конструктор получил в параметре `matchParams` не массив, метод возвращает `0`.

## Примеры

**Пример.** Код выделяет найденный фрагмент тегом `mark`:

```php
<?php
use Bitrix\Main\Text\DateConverter;
use Bitrix\Main\Text\HtmlFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = 'Сдать отчет завтра утром';
$results = DateConverter::decode($title);

if (!empty($results))
{
    $position = $results[0]->getTextPosition();
    $length = $results[0]->getTextLength();

    echo HtmlFilter::encode(mb_substr($title, 0, $position))
        . '<mark>' . HtmlFilter::encode(mb_substr($title, $position, $length)) . '</mark>'
        . HtmlFilter::encode(mb_substr($title, $position + $length));
}
```

Код выведет `Сдать отчет <mark>завтра утром</mark>`.

## Смотрите также

- [DateConverterResult::getTextPosition](get-text-position.md)
- [HtmlFilter::encode](../html-filter/encode.md)
