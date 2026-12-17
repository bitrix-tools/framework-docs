---
title: Получить данные EXIF Image::getExifData
description: Метод Image::getExifData читает метаданные EXIF из файла изображения и возвращает их массивом в кодировке портала.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод читает из файла метаданные EXIF: ориентацию кадра, модель камеры, дату съемки. По ориентации метод [autoRotate](auto-rotate.md) разворачивает фото, снятое с поворотом.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function getExifData()
```

## Возвращаемое значение

Метод возвращает массив полей EXIF. Пустой массив он возвращает, если объект создан без файла, если расширение EXIF в PHP недоступно или если файл не содержит метаданных.

Строковые значения перекодируются из кодировки директивы `exif.encode_unicode` в кодировку текущей культуры портала.

## Особенности

Чтение файла выполняется при каждом вызове: результат не кешируется, в отличие от [getInfo](get-info.md).

Предупреждения функции `exif_read_data` подавляются, поэтому на файле без метаданных метод молча возвращает пустой массив.

## Примеры

**Пример.** Ориентация кадра берется из EXIF, если поле есть:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.jpg';
$resource = imagecreatetruecolor(640, 480);
imagejpeg($resource, $file);

$image = new Image($file);
$exifData = $image->getExifData();

echo $exifData['Orientation'] ?? 1;

unlink($file);
```

Для файла без метаданных код выведет `1`: поле `Orientation` отсутствует, срабатывает значение по умолчанию.

## Смотрите также

- [Image::autoRotate](auto-rotate.md)
- [Image::getInfo](get-info.md)
