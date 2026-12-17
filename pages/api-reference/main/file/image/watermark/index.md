---
title: Watermark — водяной знак
description: Класс Bitrix\Main\File\Image\Watermark хранит выравнивание, отступ, размер и коэффициент водяного знака и рассчитывает его положение на изображении.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\File\Image`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

`Watermark` — базовый класс водяного знака. Он хранит настройки, общие для любого знака: к какому краю прижимать, какой отступ оставить, насколько крупным рисовать. Положение знака на картинке рассчитывает [alignPosition](align-position.md).

Сам объект `Watermark` на изображение не наносится. [Image::drawWatermark](../draw-watermark.md) рисует только наследников этого класса — [TextWatermark](../text-watermark/index.md) и [ImageWatermark](../image-watermark/index.md); для объекта базового класса метод возвращает `false`. Настройки базового класса при этом работают: наследники берут их из него.

Служебный метод `createFromArray` создает знак из массива параметров фильтра `watermark` для `CFile::ResizeImageGet`, вызывать его напрямую не рекомендуется.

## Значения по умолчанию

| Свойство | Значение по умолчанию |
| --- | --- |
| Выравнивание по горизонтали | `Watermark::ALIGN_RIGHT` |
| Выравнивание по вертикали | `Watermark::ALIGN_BOTTOM` |
| Размер | `Watermark::SIZE_MEDIUM` |
| Отступ | `0` |
| Коэффициент | не задан (`null`) |

## Константы

| Константа | Значение | Смысл |
| --- | --- | --- |
| `Watermark::ALIGN_LEFT` | `left` | Прижать к левому краю или отсчитывать отступ от левого края |
| `Watermark::ALIGN_CENTER` | `center` | Выровнять по центру |
| `Watermark::ALIGN_RIGHT` | `right` | Прижать к правому краю |
| `Watermark::ALIGN_TOP` | `top` | Прижать к верхнему краю |
| `Watermark::ALIGN_BOTTOM` | `bottom` | Прижать к нижнему краю |
| `Watermark::SIZE_SMALL` | `small` | Малый размер |
| `Watermark::SIZE_MEDIUM` | `medium` | Средний размер |
| `Watermark::SIZE_BIG` | `big` | Большой размер |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает водяной знак с настройками по умолчанию | |
| [setAlignment](set-alignment.md) | Записывает выравнивание по горизонтали и вертикали | |
| [getHorizontalAlignment](get-horizontal-alignment.md) | Возвращает выравнивание по горизонтали | |
| [getVerticalAlignment](get-vertical-alignment.md) | Возвращает выравнивание по вертикали | |
| [setSize](set-size.md) | Записывает размер | |
| [getRatio](get-ratio.md) | Возвращает коэффициент | |
| [setRatio](set-ratio.md) | Записывает коэффициент | |
| [getPadding](get-padding.md) | Возвращает отступ | |
| [setPadding](set-padding.md) | Записывает отступ | |
| [alignPosition](align-position.md) | Рассчитывает положение знака на изображении | |

## Примеры

**Пример.** Положение знака 100 на 50 в картинке 800 на 600 с отступом 10:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new Watermark())->setPadding(10);
$position = new Rectangle(100, 50);
$watermark->alignPosition(800, 600, $position);

echo $position->getX() . ',' . $position->getY() . PHP_EOL;

$watermark->setAlignment(Watermark::ALIGN_CENTER, Watermark::ALIGN_CENTER);
$position = new Rectangle(100, 50);
$watermark->alignPosition(800, 600, $position);

echo $position->getX() . ',' . $position->getY();
```

Код выведет `690,540` и `350,275`.

## Смотрите также

- [Image::drawWatermark](../draw-watermark.md)
- [Изображения](../../../../../advanced/images.md)
