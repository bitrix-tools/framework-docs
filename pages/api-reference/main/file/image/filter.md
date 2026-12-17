---
title: Применить матрицу свертки Image::filter
description: Метод Image::filter применяет к загруженному изображению матрицу свертки из объекта Mask, например для повышения резкости.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод применяет к изображению матрицу свертки. Так делают повышение резкости, тиснение и другие эффекты, у которых результат каждого пикселя зависит от его окружения.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function filter(
    \Bitrix\Main\File\Image\Mask $mask
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mask\* | `\Bitrix\Main\File\Image\Mask` | Матрица свертки. Готовую матрицу резкости создает [Mask::createSharpen](mask/create-sharpen.md) |

## Возвращаемое значение

Метод возвращает `true`, если фильтр применен, и `false`, если изображение не загружено или функция `imageconvolution` вернула ошибку.

## Особенности

Матрица передается в `imageconvolution` как есть, с делителем `1` и смещением `0`. Пиксель в левом верхнем углу функция считает неверно, поэтому движок на GD отдельно пересчитывает его сам и записывает обратно.

Для GIF перед фильтром запоминается прозрачный цвет палитры, а после фильтра прозрачность восстанавливается.

## Примеры

**Пример.** К изображению применяется матрица резкости с точностью 5:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(100, 100);
imagefilledrectangle($resource, 30, 30, 70, 70, imagecolorallocate($resource, 0, 0, 255));
imagepng($resource, $file);

$image = new Image($file);
$image->load();

var_dump($image->filter(Mask::createSharpen(5)));
echo $image->getWidth() . 'x' . $image->getHeight();

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `100x100`.

## Смотрите также

- [Mask](mask/index.md)
- [Mask::createSharpen](mask/create-sharpen.md)
- [Image::blur](blur.md)
