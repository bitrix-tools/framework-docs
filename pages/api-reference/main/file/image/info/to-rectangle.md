---
title: Получить размеры прямоугольником Info::toRectangle
description: Метод Info::toRectangle возвращает ширину и высоту объектом Rectangle с нулевыми координатами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод переводит сведения о файле в объект [Rectangle](../rectangle/index.md). Такой прямоугольник сразу подходит для расчета рамки превью методом [Rectangle::resize](../rectangle/resize.md).

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function toRectangle()
```

## Возвращаемое значение

Метод возвращает новый объект [\Bitrix\Main\File\Image\Rectangle](../rectangle/index.md) с шириной и высотой из объекта. Координаты `x` и `y` в нем равны нулю.

## Особенности

Каждый вызов создает новый объект: изменения, внесенные в прямоугольник, не меняют объект `Info`.

## Примеры

**Пример.** Размеры файла переводятся в прямоугольник:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(1200, 800);
imagepng($resource, $file);

$rectangle = (new Image($file))->getInfo()->toRectangle();

echo $rectangle->getWidth() . 'x' . $rectangle->getHeight() . ' ' . $rectangle->getX() . ',' . $rectangle->getY();

unlink($file);
```

Код выведет `1200x800 0,0`.

## Смотрите также

- [Rectangle](../rectangle/index.md)
- [Rectangle::resize](../rectangle/resize.md)
