---
title: Создать формы слова для чисел Declension::__construct
description: 'Конструктор Grid\Declension сохраняет три формы слова, из которых метод get выбирает форму для числа.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Declension::__construct` создает объект с тремя формами слова. Формы задают аргументами, порядок аргументов идет от формы для одного предмета к форме для пяти.

Сигнатура метода в классе `Bitrix\Main\Grid\Declension`:

```php
public function __construct($one = "", $four = "", $five = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| one | `string` | Задает форму для числа 1 и чисел с окончанием 1, кроме 11. По умолчанию — `""` |
| four | `string` | Задает форму для чисел 2–4 и чисел с окончанием 2–4, кроме 12–14. По умолчанию — `""` |
| five | `string` | Задает форму для остальных чисел, в том числе для 0 и для чисел от 5 до 20. По умолчанию — `""` |

Сигнатура PHP не объявляет типы `one`, `four` и `five`.

Аргументы необязательные. Если вызвать конструктор без аргументов, все три свойства получат пустую строку.

## Примеры

**Пример.** Код создает объект с формами слова «элемент» и выводит их, затем создает объект без аргументов:

```php
<?php
use Bitrix\Main\Grid\Declension;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$declension = new Declension('элемент', 'элемента', 'элементов');

echo $declension->oneItem . ', ' . $declension->fourItem . ', ' . $declension->fiveItem . PHP_EOL;

$empty = new Declension();

var_dump($empty->oneItem, $empty->fourItem, $empty->fiveItem);
```

Код выведет `элемент, элемента, элементов` и три строки `string(0) ""`.

## Смотрите также

- [Declension::get](get.md)
- [Grid\Declension](index.md)
