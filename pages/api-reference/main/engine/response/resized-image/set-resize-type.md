---
title: Задать способ изменения размера ResizedImage::setResizeType
description: Метод ResizedImage::setResizeType задает, как ответ уменьшит изображение — обрежет до точного размера или впишет с сохранением пропорций.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResizedImage::setResizeType` задает способ, которым ответ уменьшит изображение до заданных ширины и высоты.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\ResizedImage`:

```php
public function setResizeType($resizeType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| resizeType\* | `int` | Задает способ изменения размера — одну из констант `BX_RESIZE_IMAGE_*` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Способы изменения размера:

| Константа | Значение | Результат |
| --- | --- | --- |
| `BX_RESIZE_IMAGE_EXACT` | `2` | Копия точно заданного размера. Ответ вырезает из центра изображения часть с пропорциями заданного размера и уменьшает ее. Края изображения в копию не попадают. Способ по умолчанию |
| `BX_RESIZE_IMAGE_PROPORTIONAL` | `1` | Ответ уменьшает изображение с сохранением пропорций, чтобы ширина и высота не превышали заданные. Изображение 800 × 600 при размере 200 × 200 станет 200 × 150 |
| `BX_RESIZE_IMAGE_PROPORTIONAL_ALT` | `0` | Ответ тоже сохраняет пропорции, но сравнивает длинную сторону изображения с заданной шириной, а короткую — с заданной высотой. Так ограничения не зависят от ориентации изображения |

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод сохраняет значение без проверки. Если значение не совпадает ни с одной константой, метод `CFile::ResizeImageGet` при отправке ответа использует `BX_RESIZE_IMAGE_PROPORTIONAL`.
- Метод `CFile::ResizeImageGet` сравнивает значение с константами строго. Строка `'2'` не равна `BX_RESIZE_IMAGE_EXACT`, и ответ уменьшит изображение с сохранением пропорций.
- Если ширина и высота не меньше исходных и метод [setFilters](set-filters.md) не задал фильтры, ответ отдает исходное изображение без копии.
- Способы с сохранением пропорций не увеличивают изображение. Способ `BX_RESIZE_IMAGE_EXACT` увеличивает вырезанную часть, если меньше исходной только одна сторона. Например, изображение 800 × 600 при размере 1000 × 100 станет 1000 × 100.
- Для каждого способа на диске хранится своя копия изображения.

## Примеры

**Пример.** Защищенный метод `prepareFile`, который вызывает `send`, создает копию и возвращает описание файла с путем к ней. Вспомогательный класс `DemoResizedImage` открывает этот метод для примера. Код уменьшает изображение 800 × 600 до размера 200 × 200 двумя способами и выводит размеры копий:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\ResizedImage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoResizedImage extends ResizedImage
{
    public function getPreparedFile(): array
    {
        return $this->prepareFile();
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
    $imageData = \CFile::GetFileArray($imageId);

    foreach ([BX_RESIZE_IMAGE_EXACT, BX_RESIZE_IMAGE_PROPORTIONAL] as $resizeType)
    {
        $response = new DemoResizedImage($imageData, 200, 200);
        $response->setResizeType($resizeType);

        $file = $response->getPreparedFile();
        [$width, $height] = getimagesize(Application::getDocumentRoot() . $file['SRC']);

        echo $resizeType . ': ' . $width . 'x' . $height . PHP_EOL;
    }
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
2: 200x200
1: 200x150
```

Метод `CFile::Delete` удаляет изображение вместе с его копиями.

## Смотрите также

- [ResizedImage::getResizeType](get-resize-type.md)
- [ResizedImage::setWidth](set-width.md)
- [ResizedImage::setFilters](set-filters.md)
