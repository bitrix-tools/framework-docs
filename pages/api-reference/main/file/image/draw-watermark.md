---
title: Нарисовать водяной знак Image::drawWatermark
description: Метод Image::drawWatermark рисует на загруженном изображении текстовый или графический водяной знак в заданном положении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод рисует на изображении водяной знак. Тип знака определяется классом объекта: [TextWatermark](text-watermark/index.md) рисует текст, [ImageWatermark](image-watermark/index.md) накладывает картинку. Положение, отступ и размер задает базовый класс [Watermark](watermark/index.md).

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function drawWatermark(
    \Bitrix\Main\File\Image\Watermark $watermark
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| watermark\* | `\Bitrix\Main\File\Image\Watermark` | Водяной знак: [TextWatermark](text-watermark/index.md) или [ImageWatermark](image-watermark/index.md) |

## Возвращаемое значение

Метод возвращает `true`, если знак нарисован, и `false`, если изображение не загружено, объект не относится ни к текстовому, ни к графическому знаку или движок вернул ошибку.

## Особенности

Текстовый знак требует файл шрифта TTF: если файла нет по указанному пути, метод возвращает `false`. Размер шрифта движок рассчитывает от ширины изображения, если ширина текста не задана явно.

Графический знак загружается из своего файла. Режим `ImageWatermark::MODE_RESIZE` сначала масштабирует знак пропорционально размеру изображения, `MODE_REPEAT` заполняет знаком весь кадр, `MODE_EXACT` накладывает его в исходном размере.

Прозрачность графического знака учитывается попиксельно, а общая непрозрачность задается методом `setAlpha`.

## Примеры

**Пример.** На красный квадрат накладывается синий графический знак:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\ImageWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$result = tempnam(sys_get_temp_dir(), 'image') . '.png';
$mark = tempnam(sys_get_temp_dir(), 'image') . '.png';

$resource = imagecreatetruecolor(20, 20);
imagefilledrectangle($resource, 0, 0, 19, 19, imagecolorallocate($resource, 255, 0, 0));
imagepng($resource, $file);

$markResource = imagecreatetruecolor(4, 4);
imagefilledrectangle($markResource, 0, 0, 3, 3, imagecolorallocate($markResource, 0, 0, 255));
imagepng($markResource, $mark);

$image = new Image($file);
$image->load();

$watermark = new ImageWatermark($mark);
var_dump($image->drawWatermark($watermark));
$image->saveAs($result);
$image->clear();

$check = imagecreatefrompng($result);
$rgb = imagecolorat($check, 19, 19);
printf('%d,%d,%d', ($rgb >> 16) & 0xFF, ($rgb >> 8) & 0xFF, $rgb & 0xFF);

unlink($file);
unlink($result);
unlink($mark);
```

Код выведет `bool(true)` и `0,0,255`: знак по умолчанию ставится в правый нижний угол.

## Смотрите также

- [Watermark](watermark/index.md)
- [Watermark::alignPosition](watermark/align-position.md)
- [Image::saveAs](save-as.md)
