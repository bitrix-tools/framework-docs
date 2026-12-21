---
title: Создать ответ по ID изображения ResizedImage::createByImageId
description: Метод ResizedImage::createByImageId находит изображение в таблице файлов по ID и создает ответ, который отдаст его уменьшенную копию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::createByImageId` находит изображение по ID методом `CFile::GetFileArray` и создает ответ, который отдаст уменьшенную копию изображения.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public static function createByImageId($imageId, $width, $height, $name = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| imageId\* | `int` | Задает ID изображения в таблице файлов |
| width\* | `int` | Задает ширину копии в пикселях. Подробнее — на странице [setWidth](set-width.md) |
| height\* | `int` | Задает высоту копии в пикселях. Подробнее — на странице [setHeight](set-height.md) |
| name | `string` или `null` | Задает имя файла для скачивания. По умолчанию — `null`, и ответ берет имя из ключа `ORIGINAL_NAME` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает новый объект `ResizedImage`. Ответ берет MIME-тип из описания файла. Способ изменения размера по умолчанию — `BX_RESIZE_IMAGE_EXACT`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ObjectNotFoundException` | Файла с таким ID нет. Сообщение — `Could not find file`, без ID |

## Особенности

- Метод не проверяет, что файл — изображение, и не проверяет права пользователя на файл. Проверьте права в действии до вызова.
- Метод создает объект класса `ResizedImage`, даже если вызвать метод у наследника.

## Примеры

**Пример.** Код создает ответ для существующего изображения и для ID, которого нет:

```php
<?php
use Bitrix\Main\Engine\Response\ResizedImage;
use Bitrix\Main\ObjectNotFoundException;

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
    $response = ResizedImage::createByImageId($imageId, 200, 150);

    echo $response->getName() . ' ' . $response->getContentType() . PHP_EOL;

    try
    {
        ResizedImage::createByImageId(999999999, 200, 150);
    }
    catch (ObjectNotFoundException $exception)
    {
        echo $exception->getMessage();
    }
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
demo_api_photo.png image/png
Could not find file
```

## Смотрите также

- [ResizedImage::createByImageData](create-by-image-data.md)
- [BFile::createByFileId](../b-file/create-by-file-id.md)
