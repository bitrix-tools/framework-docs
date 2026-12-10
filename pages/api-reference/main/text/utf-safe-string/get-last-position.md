---
title: Найти последнее вхождение подстроки UtfSafeString::getLastPosition
description: Статический метод UtfSafeString::getLastPosition возвращает позицию последнего вхождения подстроки в символах или false, если строка не в UTF-8 или подстроки нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `UtfSafeString::getLastPosition` ищет последнее вхождение подстроки функцией `mb_strrpos`. Метод считает позицию в символах, а не в байтах. Перед поиском метод проверяет, что строка в кодировке UTF-8.

Сигнатура метода в классе `Bitrix\Main\Text\UtfSafeString`:

```php
public static function getLastPosition($haystack, $needle)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| haystack\* | `string` | Задает строку, в которой нужно искать. Метод приводит значение к строке |
| needle\* | `string` | Задает подстроку для поиска |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает позицию `int` первого символа последнего вхождения. Метод считает позиции с нуля.

Метод возвращает `false` в двух случаях:

- строка `haystack` содержит байты, недопустимые в UTF-8,
- подстроки в строке нет.

Сравнивайте результат с `false` оператором `!==`. При нестрогом сравнении позиция `0` тоже равна `false`.

## Примеры

**Пример.** Код находит последнюю единицу измерения в строке и отрезает все, что перед ней:

```php
<?php
use Bitrix\Main\Text\UtfSafeString;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = 'шт.;кг;шт.';
$position = UtfSafeString::getLastPosition($units, 'шт.');

if ($position !== false)
{
    echo $position . PHP_EOL;
    echo mb_substr($units, $position);
}
```

Код выведет `7` и `шт.`. Функция `strrpos` для той же строки вернула бы позицию в байтах — `11`.

## Смотрите также

- [UtfSafeString::checkEncoding](check-encoding.md)
- [UtfSafeString::pad](pad.md)
