---
title: Получить режим наложения ImageWatermark::getMode
description: Метод ImageWatermark::getMode возвращает режим наложения водяного знака — строку, которую записал setMode, по умолчанию MODE_RESIZE.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает режим, который записан в объекте знака.

Сигнатура метода в классе `Bitrix\Main\File\Image\ImageWatermark`:

```php
public function getMode()
```

## Возвращаемое значение

Метод возвращает строку. Пока режим не меняли, это `resize` — значение константы `ImageWatermark::MODE_RESIZE`.

Метод отдает ровно то, что записал [setMode](set-mode.md), а `setMode` значение не проверяет. Поэтому одна из констант `ImageWatermark::MODE_RESIZE`, `ImageWatermark::MODE_EXACT` или `ImageWatermark::MODE_REPEAT` вернется только тогда, когда режим задавали этой константой.

## Особенности

В режиме `ImageWatermark::MODE_RESIZE` знак вписывается в рамку от размеров изображения и не увеличивается. В режиме `ImageWatermark::MODE_REPEAT` знак не масштабируется, а повторяется по изображению. В режиме `ImageWatermark::MODE_EXACT` и при любом значении, не совпавшем с константой, знак рисуется один раз как есть. Подробнее — в разделе «Как режим влияет на знак» на странице [ImageWatermark](index.md).

## Примеры

**Пример.** Режим по умолчанию и режим, заданный в объекте:

```php
<?php
use Bitrix\Main\File\Image\ImageWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new ImageWatermark();

echo $watermark->getMode() . PHP_EOL;
echo $watermark->setMode(ImageWatermark::MODE_EXACT)->getMode();
```

Код выведет `resize` и `exact`.

## Смотрите также

- [ImageWatermark::setMode](set-mode.md)
- [ImageWatermark](../index.md)
