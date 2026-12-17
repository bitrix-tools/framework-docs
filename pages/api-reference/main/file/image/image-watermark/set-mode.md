---
title: Записать режим наложения ImageWatermark::setMode
description: Метод ImageWatermark::setMode записывает режим наложения водяного знака и возвращает объект; значение не проверяется.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает в объект знака режим наложения — как знак ложится на изображение: с масштабированием, в исходном размере или повтором.

Сигнатура метода в классе `Bitrix\Main\File\Image\ImageWatermark`:

```php
public function setMode($mode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mode\* | `string` | Режим наложения: `ImageWatermark::MODE_RESIZE`, `ImageWatermark::MODE_EXACT` или `ImageWatermark::MODE_REPEAT` |

## Возвращаемое значение

Метод возвращает текущий объект `ImageWatermark`, поэтому вызовы можно выстраивать в цепочку.

## Особенности

Значение не проверяется: метод записывает любую строку. Неизвестное значение ведет себя как `MODE_EXACT` — движок масштабирует знак только при `MODE_RESIZE` и повторяет его только при `MODE_REPEAT`.

В режиме `ImageWatermark::MODE_RESIZE` размеры изображения умножаются на коэффициент `getRatio`, и знак вписывается в эту рамку методом [Rectangle::resize](../rectangle/resize.md) в режиме `Image::RESIZE_PROPORTIONAL`: знак только уменьшается, маленький знак не увеличивается. В режимах `ImageWatermark::MODE_EXACT` и `ImageWatermark::MODE_REPEAT` знак не масштабируется.

## Примеры

**Пример.** Знак повторяется по всей площади изображения:

```php
<?php
use Bitrix\Main\File\Image\ImageWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new ImageWatermark('/upload/logo.png'))
    ->setMode(ImageWatermark::MODE_REPEAT);

echo $watermark->getMode();
```

Код выведет `repeat`.

## Смотрите также

- [ImageWatermark::getMode](get-mode.md)
- [Image::drawWatermark](../draw-watermark.md)
