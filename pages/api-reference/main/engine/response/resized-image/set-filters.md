---
title: Задать фильтры копии ResizedImage::setFilters
description: Метод ResizedImage::setFilters задает фильтры для уменьшенной копии изображения — резкость и водяной знак в формате CFile::ResizeImageGet.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::setFilters` задает фильтры, которые ответ применит к уменьшенной копии изображения. Ответ передает их в метод `CFile::ResizeImageGet`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function setFilters($filters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filters\* | `array` или `null` | Задает список фильтров. Каждый фильтр — массив с ключом `name` и параметрами фильтра |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Фильтры:

| Значение `name` | Параметры | Что делает |
| --- | --- | --- |
| `sharpen` | `precision` — сила резкости, число больше нуля | Повышает резкость копии |
| `watermark` | Параметры водяного знака в формате `Bitrix\Main\File\Image\Watermark::createFromArray` | Наносит на копию водяной знак |

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

От значения зависит, какие фильтры получит копия:

| Значение | Результат |
| --- | --- |
| `null`, по умолчанию | Ответ применяет фильтр резкости `['name' => 'sharpen', 'precision' => 15]` |
| `[]` | Ответ не применяет фильтров |
| Непустой массив | Ответ применяет только перечисленные фильтры. Если заданные ширина и высота не меньше исходных, ответ все равно создает копию исходного размера и применяет к ней фильтры |

Для каждого набора фильтров на диске хранится своя копия изображения.

## Примеры

**Пример.** Действие отдает превью без фильтра резкости. Код сохраняет тестовое изображение, запускает действие из консоли и удаляет изображение в конце:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\ResizedImage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPreviewController extends Controller
{
    public function configureActions()
    {
        return [
            'preview' => [
                'prefilters' => [],
            ],
        ];
    }

    public function previewAction(int $imageId): ResizedImage
    {
        return
            ResizedImage::createByImageId($imageId, 300, 300)
                ->setResizeType(BX_RESIZE_IMAGE_PROPORTIONAL)
                ->setFilters([])
        ;
    }
}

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
    $response = (new DemoPreviewController())->run('preview', [['imageId' => $imageId]]);

    echo count($response->getFilters());
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет `0`.

## Смотрите также

- [ResizedImage::getFilters](get-filters.md)
- [ResizedImage::setResizeType](set-resize-type.md)
