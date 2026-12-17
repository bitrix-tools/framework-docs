---
title: Масштабировать изображение Image::resize
description: Метод Image::resize перерисовывает загруженное изображение из исходного прямоугольника в прямоугольник назначения по уже рассчитанной рамке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод перерисовывает изображение из одного прямоугольника в другой. Какая часть кадра попадет в результат и какие у него будут размеры, определяет пара объектов [Rectangle](rectangle/index.md), подготовленная до вызова.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function resize(
    \Bitrix\Main\File\Image\Rectangle $source,
    \Bitrix\Main\File\Image\Rectangle $destination
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| source\* | `\Bitrix\Main\File\Image\Rectangle` | Прямоугольник, который берется из загруженного изображения: ширина, высота и смещение |
| destination\* | `\Bitrix\Main\File\Image\Rectangle` | Прямоугольник результата: ширина и высота нового изображения |

## Возвращаемое значение

Метод возвращает `true`, если изображение перерисовано, и `false`, если изображение не загружено или перерисовка не удалась.

## Особенности

Метод не подбирает рамку сам: пропорции, обрезку и режим `Image::RESIZE_*` рассчитывает [Rectangle::resize](rectangle/resize.md). Типовая последовательность такая: взять текущие размеры через [getDimensions](get-dimensions.md), подготовить прямоугольники и передать их в этот метод.

Прозрачность сохраняется: для PNG и WebP холст результата заливается прозрачным цветом, для GIF восстанавливается прозрачный цвет палитры.

## Примеры

**Пример.** Кадр 640 на 480 уменьшается вдвое с сохранением пропорций:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(640, 480);
imagepng($resource, $file);

$image = new Image($file);
$image->load();

$source = $image->getDimensions();
$destination = new Rectangle(320, 240);
$source->resize($destination, Image::RESIZE_PROPORTIONAL);

var_dump($image->resize($source, $destination));
echo $image->getWidth() . 'x' . $image->getHeight();

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `320x240`.

## Смотрите также

- [Rectangle](rectangle/index.md)
- [Rectangle::resize](rectangle/resize.md)
- [Image::getDimensions](get-dimensions.md)
