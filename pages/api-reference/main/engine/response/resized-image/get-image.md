---
title: Получить описание изображения ResizedImage::getImage
description: Метод ResizedImage::getImage возвращает массив описания исходного изображения в формате CFile::GetFileArray — тот же, что метод getFile.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::getImage` возвращает массив описания исходного изображения. Унаследованный метод [getFile](../b-file/get-file.md) возвращает тот же массив.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function getImage()
```

## Возвращаемое значение

Метод возвращает массив без изменений. Это массив, который передали в метод [createByImageData](create-by-image-data.md), или результат `CFile::GetFileArray` для метода [createByImageId](create-by-image-id.md).

Массив описывает исходное изображение, а не уменьшенную копию. Ключи `WIDTH`, `HEIGHT`, `FILE_SIZE` и `SRC` содержат данные исходного файла. Метод `send` подставляет путь и размер копии в отдельный экземпляр массива. Метод `getImage` эти значения не возвращает.

## Примеры

**Пример.** Код создает ответ с копией 200 × 150 и выводит размеры исходного изображения:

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
    $response = ResizedImage::createByImageId($imageId, 200, 150);
    $imageData = $response->getImage();

    echo $imageData['WIDTH'] . 'x' . $imageData['HEIGHT'] . PHP_EOL;
    var_dump($imageData === $response->getFile());
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
800x600
bool(true)
```

## Смотрите также

- [BFile::getFile](../b-file/get-file.md)
- [ResizedImage::createByImageId](create-by-image-id.md)
