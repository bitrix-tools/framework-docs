---
title: Получить дату DateConverterResult::getDate
description: Метод DateConverterResult::getDate возвращает дату, которую DateConverter::decode вычислил по фрагменту текста.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getDate` возвращает дату результата. Метод [DateConverter::decode](../date-converter/decode.md) вычисляет ее от текущего времени. Если в тексте нет времени и уточнений, метод `decode` ставит время конца рабочего дня.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getDate()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\DateTime`, тот же, что передан в конструктор.

## Примеры

**Пример.** Код находит дату в тексте и выводит ее в формате сайта:

```php
<?php
use Bitrix\Main\Text\DateConverter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$results = DateConverter::decode('в среду в обед');

if (!empty($results))
{
    echo $results[0]->getDate()->toString();
}
```

Код выведет дату ближайшей среды со временем `14:00:00` в формате сайта.

## Смотрите также

- [DateConverterResult::getText](get-text.md)
- [DateTime](../../type/date-time/index.md)
