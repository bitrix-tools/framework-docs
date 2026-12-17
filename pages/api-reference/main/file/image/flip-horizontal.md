---
title: Отразить изображение по горизонтали Image::flipHorizontal
description: Метод Image::flipHorizontal отражает загруженное изображение по горизонтали, меняя местами левую и правую части кадра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод отражает изображение по горизонтали: левая часть кадра становится правой. Размеры изображения не меняются.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function flipHorizontal()
```

## Возвращаемое значение

Метод возвращает `true`, если отражение выполнено, и `false`, если изображение не загружено или движок вернул ошибку.

## Особенности

Метод выполняет отражение, а не поворот: он не меняет местами стороны кадра. Для разворота фото по ориентации из EXIF есть [autoRotate](auto-rotate.md), который вызывает это отражение вместе с поворотом.

## Примеры

**Пример.** Правая синяя полоса после отражения оказывается слева:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$result = tempnam(sys_get_temp_dir(), 'image') . '.png';

$resource = imagecreatetruecolor(10, 10);
imagefilledrectangle($resource, 0, 0, 9, 9, imagecolorallocate($resource, 255, 0, 0));
imagefilledrectangle($resource, 9, 0, 9, 9, imagecolorallocate($resource, 0, 0, 255));
imagepng($resource, $file);

$image = new Image($file);
$image->load();
$image->flipHorizontal();
$image->saveAs($result);
$image->clear();

$check = imagecreatefrompng($result);
$rgb = imagecolorat($check, 0, 0);
printf('%d,%d,%d', ($rgb >> 16) & 0xFF, ($rgb >> 8) & 0xFF, $rgb & 0xFF);

unlink($file);
unlink($result);
```

Код выведет `0,0,255`: слева оказался пиксель правой синей полосы.

## Смотрите также

- [Image::flipVertical](flip-vertical.md)
- [Image::autoRotate](auto-rotate.md)
