---
title: Получить ширину копии ResizedImage::getWidth
description: Метод ResizedImage::getWidth возвращает ширину уменьшенной копии изображения — значение из конструктора или из setWidth.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::getWidth` возвращает ширину уменьшенной копии изображения. Ширину передают в конструктор, в методы `createBy*` или в метод [setWidth](set-width.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function getWidth()
```

## Возвращаемое значение

Метод возвращает ширину без изменений — так, как ее передали. Например, если передали строку `'200'`, метод вернет строку.

Ширина копии на диске может отличаться от этого значения. Она зависит от способа изменения размера. Подробнее — на странице [setResizeType](set-resize-type.md).

## Примеры

**Пример.** Код создает ответ и выводит заданные размеры копии:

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

    echo $response->getWidth() . 'x' . $response->getHeight();
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет `200x150`.

## Смотрите также

- [ResizedImage::setWidth](set-width.md)
- [ResizedImage::getHeight](get-height.md)
