---
title: Получить сведения о файле Image::getInfo
description: Метод Image::getInfo возвращает ширину, высоту, формат и MIME-тип файла изображения без его загрузки в память.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод читает заголовок файла и возвращает объект [Info](info/index.md) с размерами, форматом и MIME-типом. Изображение при этом не загружается, расширение GD не требуется.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function getInfo($flashEnabled = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| flashEnabled | `bool` | Разрешает распознавать сигнатуры SWF (`FWS` и `CWS`) вместе с изображениями. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает объект [\Bitrix\Main\File\Image\Info](info/index.md) либо `null`.

#|
|| Поле | Описание ||
|| getWidth()<br>`int` | Ширина в пикселях ||
|| getHeight()<br>`int` | Высота в пикселях ||
|| getFormat()<br>`int` | Формат — третий элемент ответа `getimagesize`, то есть константа `IMAGETYPE_*`. Для GIF, JPEG, PNG, BMP и WebP значение совпадает с константой `Image::FORMAT_*`, для PSD, TIFF, ICO, JP2 и IFF своей константы в `Image` нет ||
|| getMime()<br>`string` | MIME-тип файла ||
|#

Значение `null` метод возвращает в пяти случаях: объект создан без файла, файла нет по указанному пути, файл не открывается на чтение, его первые байты не совпали ни с одной сигнатурой изображения или сигнатура совпала, но `getimagesize` вернул `false`.

## Особенности

Результат кешируется в движке: повторный вызов не читает файл заново. Кеш сбрасывается, когда движку передают другой файл.

Метод проверяет сигнатуру файла до вызова `getimagesize`, чтобы не сканировать целиком файлы неподдерживаемых форматов.

Сигнатура подтверждает только то, что файл похож на изображение. Поддерживает ли движок этот формат для обработки, проверяет [Info::isSupported](info/is-supported.md).

## Примеры

**Пример.** Сведения читаются для файла PNG:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$info = $image->getInfo();

echo $info->getWidth() . 'x' . $info->getHeight() . ' ' . $info->getMime() . ' ' . $info->getFormat();
echo PHP_EOL;
var_dump((new Image('/tmp/missing-file.png'))->getInfo());

unlink($file);
```

Код выведет `320x240 image/png 3` и `NULL`: формат PNG — это константа `Image::FORMAT_PNG` со значением `3`.

## Смотрите также

- [Info](info/index.md)
- [Image::getExifData](get-exif-data.md)
- [Image::exceedsMaxSize](exceeds-max-size.md)
