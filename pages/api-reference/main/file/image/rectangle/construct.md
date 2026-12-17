---
title: Создать прямоугольник Rectangle::__construct
description: Конструктор Rectangle::__construct создает прямоугольник с заданными шириной, высотой и смещением.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор задает ширину, высоту и смещение прямоугольника. Все четыре значения можно не указывать: по умолчанию они равны нулю.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function __construct($width = 0, $height = 0, $x = 0, $y = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width | `int` | Ширина в пикселях. По умолчанию `0` |
| height | `int` | Высота в пикселях. По умолчанию `0` |
| x | `int` | Смещение левого края по горизонтали. По умолчанию `0` |
| y | `int` | Смещение верхнего края по вертикали. По умолчанию `0` |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Конструктор вызывает сеттеры цепочкой, а сеттеры приводят значения к `int`. Дробные и строковые значения, которые можно привести к числу, сохранятся как целые.

## Примеры

**Пример.** Прямоугольник создается с размерами и смещением:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rectangle = new Rectangle(800, 600, 10, 20);

echo $rectangle->getWidth() . 'x' . $rectangle->getHeight() . ' ' . $rectangle->getX() . ',' . $rectangle->getY();
echo PHP_EOL;

$empty = new Rectangle();
echo $empty->getWidth() . 'x' . $empty->getHeight();
```

Код выведет `800x600 10,20` и `0x0`.

## Смотрите также

- [Rectangle::resize](resize.md)
