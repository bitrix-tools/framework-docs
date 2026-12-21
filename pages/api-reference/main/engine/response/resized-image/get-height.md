---
title: Получить высоту копии ResizedImage::getHeight
description: Метод ResizedImage::getHeight возвращает высоту уменьшенной копии изображения — значение из конструктора или из setHeight.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::getHeight` возвращает высоту уменьшенной копии изображения. Высоту передают в конструктор, в методы `createBy*` или в метод [setHeight](set-height.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function getHeight()
```

## Возвращаемое значение

Метод возвращает высоту без изменений — так, как ее передали.

Высота копии на диске может отличаться от этого значения. Она зависит от способа изменения размера. Подробнее — на странице [setResizeType](set-resize-type.md).

## Примеры

**Пример.** Код меняет высоту копии и выводит ее:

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

    echo $response->getHeight() . PHP_EOL;
    echo $response->setHeight(100)->getHeight();
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
150
100
```

## Смотрите также

- [ResizedImage::setHeight](set-height.md)
- [ResizedImage::getWidth](get-width.md)
