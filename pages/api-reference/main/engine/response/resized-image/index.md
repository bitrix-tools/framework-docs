---
title: ResizedImage — ответ с уменьшенной копией изображения
description: Класс Bitrix\Main\Engine\Response\ResizedImage отдает клиенту изображение из таблицы файлов, уменьшенное до заданных ширины и высоты. Действие контроллера возвращает его как ответ.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ResizedImage` — HTTP-ответ, который отдает уменьшенную копию изображения из таблицы файлов, то есть изображения, сохраненного через `CFile`. Действие контроллера возвращает объект `ResizedImage`, и ядро отправляет изображение вместо JSON. Так отдают превью и аватары нужного размера.

Ответ создают статические методы:

- [createByImageId](create-by-image-id.md) — по ID изображения,
- [createByImageData](create-by-image-data.md) — по массиву описания файла, например из `CFile::GetFileArray`.

Метод `CFile::ResizeImageGet` создает уменьшенную копию при отправке ответа. Метод сохраняет копию в каталог `/upload/resize_cache/`, и следующие запросы того же размера получают готовый файл. Методы [setResizeType](set-resize-type.md) и [setFilters](set-filters.md) задают способ изменения размера и фильтры копии.

В отличие от родительского класса [BFile](../b-file/index.md), ответ по умолчанию просит браузер показать изображение, а не скачать его.

Подробнее — в разделе [ResizedImage](../../../../../framework/request-response.md#response-resized-image) статьи «Request и Response».

{% note warning "" %}

Ответ не проверяет права пользователя на файл и не ограничивает размеры. Каждый новый размер создает на диске еще одну копию изображения. Со способом `BX_RESIZE_IMAGE_EXACT` копия может получиться больше исходного изображения. Не передавайте ширину и высоту из запроса как есть — выбирайте их из списка допустимых размеров.

{% endnote %}

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [createByImageId](create-by-image-id.md) | Создает ответ по ID изображения | |
| [createByImageData](create-by-image-data.md) | Создает ответ по массиву описания изображения | |
| [getWidth](get-width.md) | Возвращает ширину копии | |
| [setWidth](set-width.md) | Задает ширину копии | |
| [getHeight](get-height.md) | Возвращает высоту копии | |
| [setHeight](set-height.md) | Задает высоту копии | |
| [getResizeType](get-resize-type.md) | Возвращает способ изменения размера | |
| [setResizeType](set-resize-type.md) | Задает способ изменения размера | |
| [getFilters](get-filters.md) | Возвращает фильтры копии | |
| [setFilters](set-filters.md) | Задает фильтры копии | |
| [getImage](get-image.md) | Возвращает массив описания исходного изображения | |

## Наследование {#inheritance}

Класс наследует [BFile](../b-file/index.md). Класс `BFile` наследует [File](../file/index.md), а тот — [HttpResponse](../../../http-response/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct(array $file, $width, $height, $name = null)` | Принимает ширину и высоту копии вторым и третьим аргументами, имя для скачивания — четвертым. Имя и MIME-тип берет из описания файла, как конструктор `BFile` |

Класс не переопределяет метод `send`, но меняет защищенный метод `prepareFile`, который вызывает `send`. Поэтому `send` отдает уменьшенную копию вместо исходного файла.

### Унаследованные методы {#inherited-methods}

Метод [getFile](../b-file/get-file.md) работает как в классе `BFile`. Класс наследует и статические методы `createByFileId` и `createByFileData`, но они создают объект `BFile`, а не `ResizedImage`. Для уменьшенной копии используйте методы [createByImageId](create-by-image-id.md) и [createByImageData](create-by-image-data.md).

Методы `getName`, `setName`, `getContentType`, `setContentType`, `showInline`, `isShowInline`, `getCacheTime` и `setCacheTime` работают как в классе [File](../file/index.md#methods). Метод `isShowInline` по умолчанию возвращает `true`. Методы `getPath` и `setPath` на отправку `ResizedImage` не влияют.

Методы заголовков, cookie и статуса класс получает от [HttpResponse](../../../http-response/index.md#methods).

## Примеры

**Пример.** Действие контроллера отдает аватар размером 100 × 100 пикселей. Код сохраняет тестовое изображение через `CFile`, запускает действие из консоли и удаляет изображение в конце:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\ResizedImage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoAvatarController extends Controller
{
    private const SIZE = 100;

    public function configureActions()
    {
        return [
            'show' => [
                'prefilters' => [],
            ],
        ];
    }

    public function showAction(int $imageId): ResizedImage
    {
        return ResizedImage::createByImageId($imageId, self::SIZE, self::SIZE);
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
    $response = (new DemoAvatarController())->run('show', [['imageId' => $imageId]]);

    echo get_class($response) . ' ' . $response->getWidth() . 'x' . $response->getHeight() . PHP_EOL;
    var_dump($response->isShowInline());
}
finally
{
    \CFile::Delete($imageId);
}
```

Код выведет:

```text
Bitrix\Main\Engine\Response\ResizedImage 100x100
bool(true)
```

## Смотрите также

- [BFile](../b-file/index.md)
- [HttpResponse](../../../http-response/index.md)
- [Controller](../../controller/index.md)
- [Request и Response](../../../../../framework/request-response.md#response-resized-image)
