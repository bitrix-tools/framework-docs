---
title: Записать ориентацию изображения Image::setOrientation
description: Метод Image::setOrientation передает движку новое значение ориентации изображения; движок на GD его не записывает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод передает движку значение ориентации. Его вызывает [autoRotate](auto-rotate.md) после разворота кадра: в метаданных должно остаться значение `1`, иначе фото развернут повторно.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function setOrientation($orientation)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| orientation\* | `int` | Новое значение ориентации. Нормальной ориентации соответствует `1` |

## Возвращаемое значение

Метод возвращает результат движка: `true`, если значение принято, и `false`, если изображение не загружено.

## Особенности

Движок на GD ориентацию не записывает: в его реализации стоит заглушка, которая всегда возвращает `true`. Значение сохраняет движок на Imagick, он передает его методу `setImageOrientation`.

Метод не влияет на пиксели изображения, поэтому после него размеры и содержимое кадра остаются прежними.

## Примеры

**Пример.** После загрузки изображения ориентация записывается значением `1`:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();
var_dump($image->setOrientation(1));
echo $image->getWidth() . 'x' . $image->getHeight();

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `320x240`: размеры кадра не изменились.

## Смотрите также

- [Image::autoRotate](auto-rotate.md)
