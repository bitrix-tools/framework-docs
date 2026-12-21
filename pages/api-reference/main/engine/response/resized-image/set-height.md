---
title: Задать высоту копии ResizedImage::setHeight
description: Метод ResizedImage::setHeight задает высоту уменьшенной копии изображения в пикселях. Если высота равна нулю, ответ отдает изображение исходного размера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::setHeight` задает высоту уменьшенной копии изображения в пикселях. Конструктор вызывает этот метод для высоты из третьего аргумента.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function setHeight($height)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| height\* | `int` | Задает высоту копии в пикселях |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод сохраняет значение без проверки. Метод `CFile::ResizeImageGet` приводит его к целому числу при отправке ответа.
- Если высота или ширина равна нулю, меньше нуля или не число, клиент получит изображение исходного размера.
- Если высота и ширина не меньше исходных, клиент получит изображение исходного размера.
- Если меньше исходной только ширина, способ `BX_RESIZE_IMAGE_EXACT` растянет копию до заданной высоты. Например, изображение 800 × 600 при размере 100 × 1000 станет 100 × 1000.
- Не передавайте высоту из запроса как есть. Каждый новый размер создает на диске отдельную копию изображения. Пример с проверкой размера — на странице [setWidth](set-width.md).

## Примеры

**Пример.** Код задает высоту строкой. Метод сохраняет строку и не приводит ее к числу:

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
    $response->setHeight('120');

    var_dump($response->getHeight());
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет `string(3) "120"`.

## Смотрите также

- [ResizedImage::getHeight](get-height.md)
- [ResizedImage::setWidth](set-width.md)
