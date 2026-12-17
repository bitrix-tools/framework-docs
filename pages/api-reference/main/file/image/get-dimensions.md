---
title: Получить размеры Image::getDimensions
description: Метод Image::getDimensions возвращает ширину и высоту загруженного изображения объектом Rectangle.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает размеры изображения объектом [Rectangle](rectangle/index.md). Такой объект сразу подходит для [Rectangle::resize](rectangle/resize.md) и для метода [resize](resize.md).

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function getDimensions()
```

## Возвращаемое значение

Метод возвращает новый объект [\Bitrix\Main\File\Image\Rectangle](rectangle/index.md) с шириной и высотой изображения. Смещение `x` и `y` в нем равно нулю.

## Особенности

Каждый вызов создает новый объект: изменения, внесенные в прямоугольник, не влияют на изображение и не сохраняются между вызовами.

Значения берутся из изображения в памяти, поэтому метод показывает размеры после уже выполненных операций.

## Примеры

**Пример.** Размеры читаются как прямоугольник:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(640, 480);
imagepng($resource, $file);

$image = new Image($file);
$image->load();

$dimensions = $image->getDimensions();
echo $dimensions->getWidth() . 'x' . $dimensions->getHeight() . ' ' . $dimensions->getX() . ',' . $dimensions->getY();

$image->clear();
unlink($file);
```

Код выведет `640x480 0,0`.

## Смотрите также

- [Rectangle](rectangle/index.md)
- [Image::resize](resize.md)
