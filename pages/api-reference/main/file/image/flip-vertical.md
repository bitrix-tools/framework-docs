---
title: Отразить изображение по вертикали Image::flipVertical
description: Метод Image::flipVertical отражает загруженное изображение по вертикали, меняя местами верхнюю и нижнюю части кадра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод отражает изображение по вертикали: верхняя часть кадра становится нижней. Размеры изображения не меняются.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function flipVertical()
```

## Возвращаемое значение

Метод возвращает `true`, если отражение выполнено, и `false`, если изображение не загружено или движок вернул ошибку.

## Примеры

**Пример.** Нижняя синяя полоса после отражения оказывается сверху:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$result = tempnam(sys_get_temp_dir(), 'image') . '.png';

$resource = imagecreatetruecolor(10, 10);
imagefilledrectangle($resource, 0, 0, 9, 9, imagecolorallocate($resource, 255, 0, 0));
imagefilledrectangle($resource, 0, 9, 9, 9, imagecolorallocate($resource, 0, 0, 255));
imagepng($resource, $file);

$image = new Image($file);
$image->load();
$image->flipVertical();
$image->saveAs($result);
$image->clear();

$check = imagecreatefrompng($result);
$rgb = imagecolorat($check, 0, 0);
printf('%d,%d,%d', ($rgb >> 16) & 0xFF, ($rgb >> 8) & 0xFF, $rgb & 0xFF);

unlink($file);
unlink($result);
```

Код выведет `0,0,255`: сверху оказался пиксель нижней синей полосы.

## Смотрите также

- [Image::flipHorizontal](flip-horizontal.md)
- [Image::rotate](rotate.md)
