---
title: Создать ответ по описанию изображения ResizedImage::createByImageData
description: Метод ResizedImage::createByImageData создает ответ с уменьшенной копией изображения по массиву описания файла в формате CFile::GetFileArray.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::createByImageData` создает ответ с уменьшенной копией изображения по массиву описания файла. Метод подходит, если код уже получил описание, например из `CFile::GetFileArray` или из выборки таблицы файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public static function createByImageData(array $imageData, $width, $height, $name = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| imageData\* | `array` | Задает описание файла в формате `CFile::GetFileArray`. Ответ берет имя из ключа `ORIGINAL_NAME`, MIME-тип — из ключа `CONTENT_TYPE`. Для копии нужны ключи `SUBDIR`, `FILE_NAME`, `WIDTH` и `HEIGHT` |
| width\* | `int` | Задает ширину копии в пикселях. Подробнее — на странице [setWidth](set-width.md) |
| height\* | `int` | Задает высоту копии в пикселях. Подробнее — на странице [setHeight](set-height.md) |
| name | `string` или `null` | Задает имя файла для скачивания. По умолчанию — `null`, и ответ берет имя из ключа `ORIGINAL_NAME` |

Типы `width`, `height` и `name` в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает новый объект `ResizedImage`.

## Особенности

- Метод не проверяет массив и не обращается к базе данных.
- Если в массиве нет ключа `CONTENT_TYPE`, тип ответа будет `null`, а PHP выдаст предупреждение `Undefined array key`.
- Если в массиве нет ключа `ORIGINAL_NAME` и код не передал аргумент `name`, имя файла будет пустой строкой. PHP тоже выдаст предупреждение.
- Метод создает объект класса `ResizedImage`, даже если вызвать метод у наследника.

## Примеры

**Пример.** Код получает описание изображения и создает ответ с другим именем файла:

```php
<?php
use Bitrix\Main\Engine\Response\ResizedImage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$image = imagecreatetruecolor(800, 600);
ob_start();
imagepng($image);
$content = ob_get_clean();

$imageId = \CFile::SaveFile(
    [
        'name' => 'demo_api_photo.png',
        'type' => 'image/png',
        'content' => $content,
        'MODULE_ID' => 'main',
    ],
    'demo_api'
);

try
{
    $imageData = \CFile::GetFileArray($imageId);
    $response = ResizedImage::createByImageData($imageData, 200, 150, 'preview.png');

    echo $response->getName() . ' ' . $imageData['WIDTH'] . 'x' . $imageData['HEIGHT'];
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет `preview.png 800x600`.

Размеры в выводе — размеры исходного изображения из описания файла.

## Смотрите также

- [ResizedImage::createByImageId](create-by-image-id.md)
- [ResizedImage::getImage](get-image.md)
- [BFile::createByFileData](../b-file/create-by-file-data.md)
