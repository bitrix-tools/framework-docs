---
title: Получить способ изменения размера ResizedImage::getResizeType
description: Метод ResizedImage::getResizeType возвращает способ изменения размера изображения — одну из констант BX_RESIZE_IMAGE_*. По умолчанию — BX_RESIZE_IMAGE_EXACT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::getResizeType` возвращает способ, которым ответ уменьшит изображение. Метод [setResizeType](set-resize-type.md) задает способ.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function getResizeType()
```

## Возвращаемое значение

Метод возвращает значение без изменений. По умолчанию — константа `BX_RESIZE_IMAGE_EXACT` со значением `2`. Список способов — на странице [setResizeType](set-resize-type.md).

## Примеры

**Пример.** Код сравнивает способ по умолчанию с константой:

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
    $response = ResizedImage::createByImageId($imageId, 200, 200);

    var_dump($response->getResizeType() === BX_RESIZE_IMAGE_EXACT);
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет `bool(true)`.

## Смотрите также

- [ResizedImage::setResizeType](set-resize-type.md)
