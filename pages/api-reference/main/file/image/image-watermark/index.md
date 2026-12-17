---
title: ImageWatermark — водяной знак из картинки
description: Класс Bitrix\Main\File\Image\ImageWatermark задает картинку водяного знака, режим ее наложения и степень прозрачности, а выравнивание и отступ наследует от Watermark.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\File\Image`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Класс описывает водяной знак, который рисуется готовой картинкой: логотипом, полупрозрачным штампом, узором. К общим настройкам знака он добавляет путь к файлу картинки, режим наложения и прозрачность.

Объект передают в [Image::drawWatermark](../draw-watermark.md) — метод смотрит на тип знака и вызывает рисование картинкой.

## Когда использовать

- наложить логотип на фотографию товара;
- размножить мелкий знак по всей площади картинки;
- приглушить знак, чтобы он не закрывал изображение.

## Наследование

Класс наследует [Watermark](../watermark/index.md): константы `ALIGN_*` и `SIZE_*`, методы `setAlignment`, `getHorizontalAlignment`, `getVerticalAlignment`, `setSize`, `setRatio`, `getPadding`, `setPadding` и `alignPosition`. Их описание — на странице базового класса.

От базового класса отличаются конструктор и расчет коэффициента, они описаны ниже.

## Константы

| Константа | Значение | Смысл |
| --- | --- | --- |
| `ImageWatermark::SIZE_REAL` | `real` | Размер знака в натуральную величину: коэффициент `1.00` |
| `ImageWatermark::MODE_RESIZE` | `resize` | Знак вписывается в рамку — размеры изображения, умноженные на коэффициент |
| `ImageWatermark::MODE_EXACT` | `exact` | Знак рисуется в исходном размере |
| `ImageWatermark::MODE_REPEAT` | `repeat` | Знак повторяется по всей площади изображения |

## Значения по умолчанию

| Свойство | Значение по умолчанию |
| --- | --- |
| Картинка знака | не задана (`null`) |
| Режим наложения | `ImageWatermark::MODE_RESIZE` |
| Прозрачность | `1.0` |
| Выравнивание | `Watermark::ALIGN_RIGHT` по горизонтали, `Watermark::ALIGN_BOTTOM` по вертикали |
| Размер | `Watermark::SIZE_MEDIUM` |
| Коэффициент | не задан (`null`) |

## Как режим влияет на знак

Режим наложения читает `Engine::loadWatermark`, когда загружает картинку знака, поэтому от него зависит, будет ли знак масштабироваться:

- `ImageWatermark::MODE_RESIZE` — размеры изображения умножаются на коэффициент `getRatio` из раздела «Переопределенные методы», и знак вписывается в полученную рамку методом [Rectangle::resize](../rectangle/resize.md) в режиме `Image::RESIZE_PROPORTIONAL`. Масштабируется при этом исходный прямоугольник знака, а коэффициент берется как минимум из отношений ширины и высоты. Если коэффициент получается не меньше единицы, знак не увеличивается: [Rectangle::resize](../rectangle/resize.md) в этом случае возвращает `false`, а `loadWatermark` оставляет картинку знака в исходном размере.
- `ImageWatermark::MODE_EXACT` и `ImageWatermark::MODE_REPEAT` — знак не масштабируется: `loadWatermark` пропускает подгонку размеров, и картинка рисуется так, как есть.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getMode](get-mode.md) | Возвращает режим наложения | |
| [setMode](set-mode.md) | Записывает режим наложения | |
| [getAlpha](get-alpha.md) | Возвращает прозрачность | |
| [setAlpha](set-alpha.md) | Записывает прозрачность | |
| [getImageFile](get-image-file.md) | Возвращает путь к картинке знака | |
| [setImageFile](set-image-file.md) | Записывает путь к картинке знака | |

## Переопределенные методы

| Метод | Описание | Чем отличается эта реализация |
| --- | --- | --- |
| `__construct` | Создает знак с настройками по умолчанию | Принимает путь к картинке знака: `__construct($imageFile = null)`. Остальные настройки остаются такими же, как у [Watermark::__construct](../watermark/construct.md) |
| `getRatio` | Возвращает коэффициент | Если коэффициент не задан через `setRatio`, возвращает значение по размеру: `0.75` для `SIZE_BIG`, `0.20` для `SIZE_SMALL`, `1.00` для `SIZE_REAL` и `0.50` для остальных размеров. У базового класса в этом случае возвращается `null` |

## Примеры

**Пример.** Знак создается для файла, режим и коэффициент читаются из объекта:

```php
<?php
use Bitrix\Main\File\Image\ImageWatermark;
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new ImageWatermark('/upload/logo.png'))
    ->setMode(ImageWatermark::MODE_REPEAT);

echo $watermark->getImageFile() . PHP_EOL;
echo $watermark->getMode() . PHP_EOL;
var_dump($watermark->getRatio());

$watermark->setSize(Watermark::SIZE_BIG);
var_dump($watermark->getRatio());
```

Код выведет `/upload/logo.png`, `repeat`, `float(0.5)` и `float(0.75)`.

## Смотрите также

- [Watermark](../watermark/index.md)
- [Image::drawWatermark](../draw-watermark.md)
- [TextWatermark](../text-watermark/index.md)
