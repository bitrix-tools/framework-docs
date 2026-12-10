---
title: Перевести строку в верхний регистр StringHelper::strtoupper
description: Статический метод StringHelper::strtoupper переводит строку в верхний регистр функцией mb_strtoupper и запоминает результат до конца работы скрипта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StringHelper::strtoupper` переводит строку в верхний регистр функцией `mb_strtoupper`. Метод меняет регистр и латинских, и кириллических букв.

Сигнатура метода в классе `Bitrix\Main\Text\StringHelper`:

```php
public static function strtoupper($str)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| str\* | `string` | Задает строку |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку в верхнем регистре.

## Особенности

Метод запоминает результат для каждой строки до конца работы скрипта. Повторный вызов с той же строкой возвращает сохраненный результат. Пустой результат и результат `'0'` метод вычисляет заново при каждом вызове.

## Примеры

**Пример.** Код переводит обозначение единицы измерения в верхний регистр:

```php
<?php
use Bitrix\Main\Text\StringHelper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo StringHelper::strtoupper('шт. kg');
```

Код выведет `ШТ. KG`.

## Смотрите также

- [StringHelper::camel2snake](camel2snake.md)
- [StringHelper::snake2camel](snake2camel.md)
