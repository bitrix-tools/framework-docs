---
title: Создать атрибуты по ID файла ItemAttributes::buildByFileId
description: Метод ItemAttributes::buildByFileId читает данные файла из таблицы файлов и создает атрибуты для просмотрщика. Если файла нет, выбрасывает исключение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ItemAttributes::buildByFileId` создает атрибуты просмотрщика для файла из таблицы файлов, то есть для файла, который сохранили методом `CFile::SaveFile`. Вызывайте метод, когда отсутствие файла — ошибка данных и код должен ее обработать.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public static function buildByFileId($fileId, $sourceUri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileId\* | `int` | Задает ID файла |
| sourceUri\* | `string` или `Uri` | Задает адрес, по которому браузер получит файл. Попадает в атрибут `data-src` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали, — `ItemAttributes` или его наследника. В объекте уже заданы атрибуты `data-viewer`, `data-viewer-type` и `data-src`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | В таблице файлов нет файла с ID `fileId` |
| `\Bitrix\Main\SystemException` | Обработчик события [onPreviewRendererBuildList](../renderer/renderer/index.md#register) или [onTransformationBuildList](../transformation/transformation/index.md#register) модуля `main` вернул не массив либо массив с неподходящим классом |

## Особенности

- Метод не проверяет адрес `sourceUri` и права пользователя на файл. Проверяйте права в обработчике, который отдает файл по этому адресу. Как подготовить обработчик — в разделе [Подготовить точку отдачи файла](../../../../../ui/ui-viewer.md#file-endpoint) статьи о просмотрщике.
- Если данные файла уже есть в массиве, вызовите [buildByFileData](build-by-file-data.md). Тогда класс не прочитает данные файла повторно.

## Примеры

**Пример.** Код сохраняет текстовый файл, создает для него атрибуты и выводит тип просмотрщика. Затем код передает ID, которого нет в таблице файлов:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Config\Option;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fileId = \CFile::SaveFile(
    [
        'name' => 'demo_api_readme.txt',
        'type' => 'text/plain',
        'content' => 'Assembly instructions',
        'MODULE_ID' => 'main',
    ],
    'demo_api'
);

try
{
    $attributes = ItemAttributes::buildByFileId($fileId, '/local/show-file.php?fileId=' . $fileId);
    echo $attributes->getViewerType() . ' ';

    ItemAttributes::buildByFileId(0, '/local/show-file.php?fileId=0');
}
catch (ArgumentException $exception)
{
    echo $exception->getParameter() . ': ' . $exception->getMessage();
}
finally
{
    \CFile::Delete($fileId);

    $uploadDir = Option::get('main', 'upload_dir', 'upload');
    $directory = new Directory($_SERVER['DOCUMENT_ROOT'] . '/' . $uploadDir . '/demo_api');
    if ($directory->isExists() && count($directory->getChildren()) === 0)
    {
        $directory->delete();
    }
}
```

Код выведет `code fileId: Invalid fileId`.

## Смотрите также

- [ItemAttributes::tryBuildByFileId](try-build-by-file-id.md)
- [ItemAttributes::buildByFileData](build-by-file-data.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
