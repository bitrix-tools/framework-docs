---
title: Развернуть изображение по ориентации EXIF Image::autoRotate
description: Метод Image::autoRotate поворачивает и отражает загруженное изображение по значению Orientation из EXIF, чтобы кадр стал нормально ориентированным.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод исправляет ориентацию фото, снятого с поворотом камеры. Значение ориентации берут из EXIF методом [getExifData](get-exif-data.md), поле `Orientation`.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function autoRotate($orientation)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| orientation\* | `int` | Значение `Orientation` из EXIF. Значения `1` и меньше означают нормальную ориентацию |

## Возвращаемое значение

Метод возвращает `true`, если ориентацию исправили, и `false`, если значение меньше либо равно `1` или если движок работает с подмененным изображением-заглушкой.

## Особенности

Поворот и отражение для каждого значения ориентации:

| Orientation | Поворот | Отражение |
| --- | --- | --- |
| `2` | нет | по горизонтали |
| `3` | 180 градусов | нет |
| `4` | 180 градусов | по горизонтали |
| `5` | 90 градусов | по горизонтали |
| `6` | 90 градусов | нет |
| `7` | 270 градусов | по горизонтали |
| `8` | 270 градусов | нет |

После разворота метод записывает ориентацию `1` через [setOrientation](set-orientation.md). Результаты поворота и отражения он не проверяет: если движок вернул `false`, метод все равно сообщает `true`.

Подмененное изображение-заглушку не разворачивают, поэтому для него метод сразу возвращает `false`.

## Примеры

**Пример.** Кадр 320 на 240 с ориентацией `6` разворачивается в 240 на 320:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();
var_dump($image->autoRotate(6));
echo $image->getWidth() . 'x' . $image->getHeight();
echo PHP_EOL;
var_dump($image->autoRotate(1));

$image->clear();
unlink($file);
```

Код выведет `bool(true)`, `240x320` и `bool(false)`.

## Смотрите также

- [Image::getExifData](get-exif-data.md)
- [Image::rotate](rotate.md)
- [Image::setOrientation](set-orientation.md)
