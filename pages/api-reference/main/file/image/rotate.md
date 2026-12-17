---
title: Повернуть изображение Image::rotate
description: Метод Image::rotate поворачивает загруженное изображение на заданный угол по часовой стрелке и заливает появившийся фон указанным цветом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод поворачивает изображение по часовой стрелке. Углы, не кратные 90 градусам, дают наклонный кадр, а свободные углы заливаются цветом фона.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function rotate(
    $angle,
    ?\Bitrix\Main\File\Image\Color $bgColor = null
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| angle\* | `float` | Угол поворота в градусах по часовой стрелке |
| bgColor | `\Bitrix\Main\File\Image\Color` | Цвет фона на месте свободных углов: объект [Color](color/index.md). По умолчанию — `null`, тогда используется непрозрачный черный цвет `new Color()` |

## Возвращаемое значение

Метод возвращает `true`, если изображение повернуто, и `false`, если изображение не загружено или поворот не удался.

## Особенности

Движок на GD пересчитывает угол в обратную сторону, потому что функция `imagerotate` считает против часовой стрелки. Для поворота на 90 градусов по часовой стрелке ей передается 270.

Угол из EXIF в этот метод напрямую не передают: для этого есть [autoRotate](auto-rotate.md).

## Примеры

**Пример.** Кадр 320 на 240 поворачивается на 90 градусов, и стороны меняются местами:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();
var_dump($image->rotate(90));
echo $image->getWidth() . 'x' . $image->getHeight();

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `240x320`.

## Смотрите также

- [Image::autoRotate](auto-rotate.md)
- [Image::flipHorizontal](flip-horizontal.md)
