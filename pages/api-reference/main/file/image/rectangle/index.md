---
title: Rectangle — прямоугольник изображения
description: Класс Bitrix\Main\File\Image\Rectangle описывает прямоугольник на изображении и рассчитывает рамку для превью в режимах Image::RESIZE_*.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\File\Image`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объект `Rectangle` хранит ширину, высоту и смещение. В обработке изображений он выполняет две роли: описывает область, которую берут из исходной картинки, и описывает размеры результата.

Главный метод — [resize](resize.md). Он рассчитывает, как вписать или обрезать картинку под нужную рамку. Результат расчета передают в [Image::resize](../resize.md), который и перерисовывает пиксели. Те же объекты возвращают [Image::getDimensions](../get-dimensions.md) и [Info::toRectangle](../info/to-rectangle.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает прямоугольник с размерами и смещением | |
| [getWidth](get-width.md) | Возвращает ширину | |
| [setWidth](set-width.md) | Записывает ширину | |
| [getHeight](get-height.md) | Возвращает высоту | |
| [setHeight](set-height.md) | Записывает высоту | |
| [getX](get-x.md) | Возвращает смещение по горизонтали | |
| [setX](set-x.md) | Записывает смещение по горизонтали | |
| [getY](get-y.md) | Возвращает смещение по вертикали | |
| [setY](set-y.md) | Записывает смещение по вертикали | |
| [resize](resize.md) | Рассчитывает рамку в одном из режимов `Image::RESIZE_*` | |
| [scale](scale.md) | Умножает размеры и смещение на коэффициент | |

## Как работает resize

Метод [resize](resize.md) меняет переданные ему объекты и возвращает не «успех», а ответ на вопрос «нужно ли перерисовывать изображение».

| Режим | Что меняется | Когда возвращает `true` |
| --- | --- | --- |
| `Image::RESIZE_PROPORTIONAL` | Прямоугольник назначения | Изображение уменьшается |
| `Image::RESIZE_PROPORTIONAL_ALT` | Прямоугольник назначения | Изображение уменьшается |
| `Image::RESIZE_EXACT` | Исходный прямоугольник | Размеры отличаются и обрезка рассчитана |

Метод возвращает `false`, если у любого из прямоугольников нулевая сторона, если размеры совпадают или если режим неизвестен.

## Примеры

**Пример.** Одна и та же картинка 1200 на 800 вписывается в рамку 200 на 200 всеми тремя режимами:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach ([Image::RESIZE_PROPORTIONAL, Image::RESIZE_PROPORTIONAL_ALT, Image::RESIZE_EXACT] as $mode)
{
    $source = new Rectangle(1200, 800);
    $destination = new Rectangle(200, 200);

    $resized = $source->resize($destination, $mode);

    printf(
        "%d: %s, source %d,%d %dx%d, destination %dx%d\n",
        $mode,
        $resized ? 'true' : 'false',
        $source->getX(),
        $source->getY(),
        $source->getWidth(),
        $source->getHeight(),
        $destination->getWidth(),
        $destination->getHeight()
    );
}
```

Код выведет:

```text
1: true, source 0,0 1200x800, destination 200x133
0: true, source 0,0 1200x800, destination 200x133
2: true, source 200,0 800x800, destination 200x200
```

## Смотрите также

- [Image::resize](../resize.md)
- [Info::toRectangle](../info/to-rectangle.md)
- [Изображения](../../../../../advanced/images.md)
