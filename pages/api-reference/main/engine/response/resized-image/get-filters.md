---
title: Получить фильтры копии ResizedImage::getFilters
description: Метод ResizedImage::getFilters возвращает фильтры, которые ответ применит к уменьшенной копии изображения. По умолчанию — null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::getFilters` возвращает фильтры, которые ответ применит к уменьшенной копии изображения. Метод [setFilters](set-filters.md) задает фильтры.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function getFilters()
```

## Возвращаемое значение

Метод возвращает значение без изменений. По умолчанию — `null`. С этим значением ответ применяет к копии фильтр резкости. Подробнее — на странице [setFilters](set-filters.md).

## Примеры

**Пример.** Код выводит фильтры по умолчанию и после вызова `setFilters`:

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

    var_dump($response->getFilters());

    $response->setFilters([]);

    var_dump($response->getFilters());
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
NULL
array(0) {
}
```

## Смотрите также

- [ResizedImage::setFilters](set-filters.md)
