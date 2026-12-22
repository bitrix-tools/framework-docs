---
title: FilePreviewTable — ORM-класс превью файлов просмотрщика
description: Класс Bitrix\Main\UI\Viewer\FilePreviewTable хранит связь файла с его конвертированной копией и картинкой-превью для просмотрщика ui.viewer. Класс удаляет превью вместе с исходным файлом и чистит старые превью агентом.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Viewer`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FilePreviewTable` — ORM-класс превью файлов. Одна запись связывает исходный файл с его копией для просмотра и картинкой-превью. Модуль `transformer` создает копию и картинку, когда конвертирует файл для просмотрщика `ui.viewer`, например документ в PDF или видео в MP4. Как просмотрщик открывает файлы и когда запускается конвертация — в статье [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md).

Классы ядра сами создают и читают записи. Класс `Bitrix\Main\UI\Viewer\Transformation\CallbackHandler` обращается к ним после конвертации, а класс `Bitrix\Main\UI\Viewer\PreviewManager` — когда отдает копию просмотрщику. Код приложения обращается к классу, чтобы узнать, есть ли у файла готовое превью, или чтобы удалить старые превью раньше агента.

Класс финальный (`final`) — наследовать его нельзя.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [deleteOld](delete-old.md) | Удаляет превью, которые давно не открывали | |
| [deleteOldAgent](delete-old-agent.md) | Удаляет старые превью и возвращает вызов для следующего запуска агента | |

## Поля {#fields}

### Основные поля

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `ID` | `IntegerField` | нет | Идентификатор записи. Первичный ключ, значение назначается автоматически |
| `FILE_ID` | `IntegerField` | да | Идентификатор исходного файла |
| `PREVIEW_ID` | `IntegerField` | нет | Идентификатор файла с копией для просмотра, например PDF для документа или MP4 для видео |
| `PREVIEW_IMAGE_ID` | `IntegerField` | нет | Идентификатор картинки-превью в формате JPG |
| `CREATED_AT` | `DatetimeField` | нет | Дата создания записи. По умолчанию — текущие дата и время |
| `TOUCHED_AT` | `DatetimeField` | нет | Дата, когда просмотрщик последний раз получил копию. По умолчанию — текущие дата и время. Класс `PreviewManager` обновляет поле каждый раз, когда отдает копию, а метод [deleteOld](delete-old.md) отбирает записи по этому полю |

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `FILE` | `Bitrix\Main\FileTable` | Исходный файл из `FILE_ID`, соединение `INNER JOIN` |
| `PREVIEW` | `Bitrix\Main\FileTable` | Файл копии из `PREVIEW_ID`, соединение `LEFT JOIN` |
| `PREVIEW_IMAGE` | `Bitrix\Main\FileTable` | Картинка-превью из `PREVIEW_IMAGE_ID`, соединение `LEFT JOIN` |

## Как класс удаляет файлы превью {#cleanup}

Обработчики событий класса удаляют файлы копии и картинки вместе с записью. Код приложения не вызывает обработчики напрямую — их вызывает ядро. Поэтому у обработчиков нет своих страниц в справочнике.

Класс объявляет два обработчика:

- `onFileDelete` — обработчик события `OnFileDelete` модуля `main`. Модуль `main` подписывает его при установке. Когда метод `CFile::Delete` удаляет исходный файл, обработчик находит все записи с этим `FILE_ID`, удаляет файлы копии и картинки и сами записи.
- `onDelete` — обработчик события ORM. Когда код удаляет запись методом `FilePreviewTable::delete`, обработчик удаляет файлы копии и картинки этой записи. Исходный файл остается.

Оба обработчика удаляют файлы защищенным методом `deleteContent`. Метод запоминает запись до конца выполнения скрипта и не удаляет ее файлы второй раз.

Агент [deleteOldAgent](delete-old-agent.md) удаляет старые превью. Модуль `main` регистрирует агента при установке. Агент запускается раз в сутки.

{% note warning "" %}

Метод `FilePreviewTable::delete` удаляет файлы копии и картинки записи. Чтобы отвязать превью и оставить файлы, обновите запись методом `update`, а не удаляйте ее.

{% endnote %}

**Пример.** Код создает два исходных файла с копиями и записи превью. Затем код удаляет первый исходный файл методом `CFile::Delete`, а вторую запись — методом `FilePreviewTable::delete`. Файлы примера лежат в каталоге `demo_api_preview` внутри каталога загрузок. Блок `finally` удаляет оставшиеся файлы, записи и пустой каталог:

```php
<?php
use Bitrix\Main\Config\Option;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Viewer\FilePreviewTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function demoApiSaveFile(string $name): int
{
    return (int)CFile::SaveFile([
        'name' => $name,
        'type' => 'text/plain',
        'content' => $name . ' ' . uniqid('', true),
        'MODULE_ID' => 'main',
    ], 'demo_api_preview');
}

function demoApiFileState(int $fileId): string
{
    return CFile::GetByID($fileId)->Fetch() ? 'есть' : 'удален';
}

$fileIds = [];
$rowIds = [];

try
{
    // Первая запись: удаляем исходный файл
    $fileIds['source1'] = demoApiSaveFile('demo_api_source1.txt');
    $fileIds['preview1'] = demoApiSaveFile('demo_api_preview1.txt');
    $rowIds[] = $rowId = FilePreviewTable::add([
        'FILE_ID' => $fileIds['source1'],
        'PREVIEW_ID' => $fileIds['preview1'],
    ])->getId();

    CFile::Delete($fileIds['source1']);

    echo 'CFile::Delete: запись ' . (FilePreviewTable::getRowById($rowId) ? 'есть' : 'удалена')
        . ', файл превью ' . demoApiFileState($fileIds['preview1']) . PHP_EOL;

    // Вторая запись: удаляем саму запись
    $fileIds['source2'] = demoApiSaveFile('demo_api_source2.txt');
    $fileIds['preview2'] = demoApiSaveFile('demo_api_preview2.txt');
    $rowIds[] = $rowId = FilePreviewTable::add([
        'FILE_ID' => $fileIds['source2'],
        'PREVIEW_ID' => $fileIds['preview2'],
    ])->getId();

    FilePreviewTable::delete($rowId);

    echo 'FilePreviewTable::delete: исходный файл ' . demoApiFileState($fileIds['source2'])
        . ', файл превью ' . demoApiFileState($fileIds['preview2']) . PHP_EOL;
}
finally
{
    foreach ($fileIds as $fileId)
    {
        CFile::Delete($fileId);
    }

    foreach ($rowIds as $rowId)
    {
        FilePreviewTable::delete($rowId);
    }

    // Удаляем каталог примера, если в нем не осталось файлов
    $path = $_SERVER['DOCUMENT_ROOT'] . '/' . Option::get('main', 'upload_dir', 'upload') . '/demo_api_preview';
    if (is_dir($path))
    {
        $files = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($path, FilesystemIterator::SKIP_DOTS));
        if (iterator_count($files) === 0)
        {
            Directory::deleteDirectory($path);
        }
    }
}
```

Код выведет:

```text
CFile::Delete: запись удалена, файл превью удален
FilePreviewTable::delete: исходный файл есть, файл превью удален
```

Когда код удалил исходный файл, обработчик `onFileDelete` удалил и запись, и файл копии. Метод `FilePreviewTable::delete` удалил файл копии, а исходный файл остался.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают так же, как в классе [DataManager](../../../orm/data/data-manager/index.md). Метод `delete` дополнительно удаляет файлы копии и картинки — подробнее в разделе [Как класс удаляет файлы превью](index.md#cleanup).

## Смотрите также

- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
- [ItemAttributes](../item-attributes/index.md)
- [Агенты и фоновые задачи](../../../../../framework/background-jobs.md)
