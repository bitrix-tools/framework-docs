---
title: Проверить превышение размеров Image::exceedsMaxSize
description: Метод Image::exceedsMaxSize проверяет по настройкам движка, превышает ли файл изображения предельные размеры.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сравнивает размеры файла с пределом, заданным в настройках движка. Загрузка изображения в память для этого не нужна.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function exceedsMaxSize(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если изображение не вписывается в предельные размеры, и `false`, если вписывается, если сведения о файле не получены или если предел не задан.

## Особенности

Предел берется из настроек движка: параметр `maxSize` в виде пары ширина и высота. Движок, который создает конструктор, работает без настроек, поэтому у обычного объекта `Image` предел не задан и метод всегда возвращает `false`.

Проверка идет по режиму `Image::RESIZE_PROPORTIONAL`: изображение, которое больше предела хотя бы по одной стороне, считается превышающим.

## Примеры

**Пример.** Для изображения 320 на 240 задан предел 100 на 100:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
var_dump($image->exceedsMaxSize());

$image->setEngine(new Image\Gd(null, ['maxSize' => [100, 100]]));
var_dump($image->exceedsMaxSize());

unlink($file);
```

Код выведет `bool(false)` без предела и `bool(true)` с пределом 100 на 100.

## Смотрите также

- [Image::getInfo](get-info.md)
- [Image::setEngine](set-engine.md)
