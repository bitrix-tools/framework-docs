---
title: Получить ширину Image::getWidth
description: Метод Image::getWidth возвращает ширину загруженного в память изображения с учетом уже выполненных поворотов и масштабирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает ширину изображения в памяти. После поворота на 90 градусов или масштабирования он показывает новое значение, а не исходное.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function getWidth()
```

## Возвращаемое значение

Метод возвращает `int` — ширину в пикселях.

## Особенности

Метод работает с загруженным изображением, а не с файлом. Ширину файла без загрузки возвращает [getInfo](get-info.md), и только она доступна до вызова [load](load.md).

## Примеры

**Пример.** Ширина читается до и после поворота:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();
echo $image->getWidth() . PHP_EOL;

$image->rotate(90);
echo $image->getWidth();

$image->clear();
unlink($file);
```

Код выведет `320` и `240`.

## Смотрите также

- [Image::getHeight](get-height.md)
- [Image::getDimensions](get-dimensions.md)
- [Image::getInfo](get-info.md)
