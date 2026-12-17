---
title: Получить файл знака ImageWatermark::getImageFile
description: Метод ImageWatermark::getImageFile возвращает путь к картинке водяного знака или null, если путь не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает путь, который записан в объекте знака.

Сигнатура метода в классе `Bitrix\Main\File\Image\ImageWatermark`:

```php
public function getImageFile()
```

## Возвращаемое значение

Метод возвращает строку с физическим путем к картинке или `null`, если путь не задан.

## Особенности

Путь проверяется не при записи, а при наложении: если файла нет, [Image::drawWatermark](../draw-watermark.md) вернет `false`.

## Примеры

**Пример.** Путь из конструктора и путь, записанный сеттером:

```php
<?php
use Bitrix\Main\File\Image\ImageWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new ImageWatermark('/upload/logo.png');
echo $watermark->getImageFile() . PHP_EOL;

$watermark->setImageFile('/upload/stamp.png');
echo $watermark->getImageFile();
```

Код выведет `/upload/logo.png` и `/upload/stamp.png`.

## Смотрите также

- [ImageWatermark::setImageFile](set-image-file.md)
- [Image::drawWatermark](../draw-watermark.md)
