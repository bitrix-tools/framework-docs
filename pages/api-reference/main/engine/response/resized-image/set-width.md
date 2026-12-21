---
title: Задать ширину копии ResizedImage::setWidth
description: Метод ResizedImage::setWidth задает ширину уменьшенной копии изображения в пикселях. Если ширина равна нулю, ответ отдает изображение исходного размера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::setWidth` задает ширину уменьшенной копии изображения в пикселях. Конструктор вызывает этот метод для ширины из второго аргумента.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function setWidth($width)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width\* | `int` | Задает ширину копии в пикселях |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод сохраняет значение без проверки. Метод `CFile::ResizeImageGet` приводит его к целому числу при отправке ответа.
- Если ширина или высота равна нулю, меньше нуля или не число, клиент получит изображение исходного размера.
- Если ширина и высота не меньше исходных, клиент получит изображение исходного размера.
- Если меньше исходной только высота, способ `BX_RESIZE_IMAGE_EXACT` растянет копию до заданной ширины. Например, изображение 800 × 600 при размере 1000 × 100 станет 1000 × 100.
- Не передавайте ширину из запроса как есть — выбирайте ее из списка допустимых значений. Каждый новый размер создает на диске отдельную копию в каталоге `/upload/resize_cache/`.

## Примеры

**Пример.** Действие принимает размер превью из запроса и допускает только два значения. Код сохраняет тестовое изображение, вызывает действие с допустимым и недопустимым размером и удаляет изображение в конце:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\ResizedImage;
use Bitrix\Main\Error;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPreviewController extends Controller
{
    private const SIZES = [100, 300];

    public function configureActions()
    {
        return [
            'preview' => [
                'prefilters' => [],
            ],
        ];
    }

    public function previewAction(int $imageId, int $size): ?ResizedImage
    {
        if (!in_array($size, self::SIZES, true))
        {
            $this->addError(new Error('Unsupported size'));

            return null;
        }

        return
            ResizedImage::createByImageId($imageId, 0, 0)
                ->setWidth($size)
                ->setHeight($size)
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
    foreach ([300, 5000] as $size)
    {
        $controller = new DemoPreviewController();
        $response = $controller->run('preview', [['imageId' => $imageId, 'size' => $size]]);

        echo $response === null
            ? $controller->getErrors()[0]->getMessage() . PHP_EOL
            : $response->getWidth() . PHP_EOL
        ;
    }
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
300
Unsupported size
```

## Смотрите также

- [ResizedImage::getWidth](get-width.md)
- [ResizedImage::setHeight](set-height.md)
- [ResizedImage::setResizeType](set-resize-type.md)
