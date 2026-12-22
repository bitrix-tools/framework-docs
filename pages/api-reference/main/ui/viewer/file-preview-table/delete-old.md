---
title: Удалить старые превью FilePreviewTable::deleteOld
description: Метод FilePreviewTable::deleteOld удаляет копии файлов для просмотрщика, которые не открывали дольше заданного числа дней, — по умолчанию 22 дня, не больше 20 записей за вызов. Картинку-превью метод оставляет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FilePreviewTable::deleteOld` удаляет копии файлов для просмотрщика, которые давно не открывали. Копии занимают место в каталоге загрузок, а нужны только для просмотра. Агент [deleteOldAgent](delete-old-agent.md) вызывает метод раз в сутки. Вызывайте метод сами, если нужно освободить место раньше.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\FilePreviewTable`:

```php
public static function deleteOld($dayToDeath = 22, $portion = 20)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| dayToDeath | `int` | Задает срок в днях. Метод отбирает записи, у которых дата `TOUCHED_AT` раньше сегодняшней даты минус этот срок. По умолчанию — `22` |
| portion | `int` | Задает, сколько записей метод обрабатывает за вызов. По умолчанию — `20`. Значение `0` снимает ограничение |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод удаляет превью всего сайта. У метода нет параметра, чтобы отобрать записи одного модуля или файла.
- Метод отбирает записи, у которых дата `TOUCHED_AT` пустая или раньше срока. Он не задает порядок записей, поэтому в порцию попадают записи в том порядке, в каком их возвращает база данных.
- Если у записи есть картинка-превью `PREVIEW_IMAGE_ID`, метод удаляет только файл копии, очищает поле `PREVIEW_ID` и оставляет запись с картинкой. Обработчик `onFileDelete` удаляет картинку вместе с исходным файлом. Метод больше не отбирает такую запись, и она не занимает место в порции.
- Если картинки нет, метод удаляет файл копии и саму запись.
- Метод удаляет файлы методом `CFile::Delete` — с диска и из таблицы файлов. Откат транзакции базы данных не возвращает удаленные файлы.
- Класс `PreviewManager` обновляет дату `TOUCHED_AT`, когда просмотрщик получает копию файла. Метод не удаляет копию, которую часто открывают.

## Примеры

{% note warning "" %}

Метод удаляет старые превью всего сайта, а не только записи примера. Пример ниже вызывает метод, только если других старых превью на сайте нет. На сайте, где модуль `transformer` уже конвертировал файлы для просмотрщика, старые превью обычно есть, и пример выведет только строку «На сайте есть другие старые превью, пример не вызывает deleteOld».

{% endnote %}

**Пример.** Код создает три записи превью со своими файлами — две старые и одну свежую. У одной из старых записей есть картинка. Затем код отбирает записи по тем же условиям, что и метод, — таким же объектным фильтром. Фильтр-массив с условием `'!=PREVIEW_ID' => null` строит другой SQL-запрос, потому что считает значение `0` пустым. Если в отбор попали только записи примера, код вызывает `deleteOld` и выводит, что осталось. Блок `finally` удаляет файлы, записи и пустой каталог `demo_api_preview` в каталоге загрузок:

```php
<?php
use Bitrix\Main\Config\Option;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\ORM\Query\Query;
use Bitrix\Main\Type\Date;
use Bitrix\Main\Type\DateTime;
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

$fileIds = [];
$rowIds = [];

try
{
    // Две старые записи и одна свежая. У второй старой записи есть картинка
    $rows = [
        'old' => [false, (new DateTime())->add('-30 days')],
        'oldWithImage' => [true, (new DateTime())->add('-30 days')],
        'fresh' => [false, new DateTime()],
    ];
    foreach ($rows as $key => [$withImage, $touchedAt])
    {
        $fileIds[$key] = demoApiSaveFile('demo_api_' . $key . '.txt');
        $fields = [
            'FILE_ID' => $fileIds[$key],
            'PREVIEW_ID' => $fileIds[$key . 'Preview'] = demoApiSaveFile('demo_api_' . $key . '_preview.txt'),
            'TOUCHED_AT' => $touchedAt,
        ];
        if ($withImage)
        {
            $fields['PREVIEW_IMAGE_ID'] = $fileIds[$key . 'Image'] = demoApiSaveFile('demo_api_' . $key . '_image.txt');
        }

        $rowIds[$key] = (int)FilePreviewTable::add($fields)->getId();
    }

    // Те же условия отбора, что в deleteOld: превью старше 22 дней
    $candidates = FilePreviewTable::query()
        ->setSelect(['ID'])
        ->where(Query::filter()
            ->logic('or')
            ->whereNull('TOUCHED_AT')
            ->where('TOUCHED_AT', '<', (new Date())->add('-22 day')))
        ->where(Query::filter()
            ->logic('or')
            ->whereNotNull('PREVIEW_ID')
            ->whereNull('PREVIEW_IMAGE_ID'))
        ->fetchAll();
    $candidateIds = array_map('intval', array_column($candidates, 'ID'));

    // Метод удаляет превью всего сайта, поэтому код вызывает его, только если отобраны лишь записи примера
    if ($candidateIds && !array_diff($candidateIds, $rowIds))
    {
        FilePreviewTable::deleteOld(22, count($candidateIds));

        foreach ($rowIds as $key => $rowId)
        {
            $row = FilePreviewTable::getRowById($rowId);
            echo $key . ': ' . ($row
                ? 'превью ' . ($row['PREVIEW_ID'] ? 'есть' : 'удалено') . ', картинка ' . ($row['PREVIEW_IMAGE_ID'] ? 'есть' : 'нет')
                : 'запись удалена') . PHP_EOL;
        }
    }
    else
    {
        echo 'На сайте есть другие старые превью, пример не вызывает deleteOld';
    }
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

Если других старых превью на сайте нет, код выведет:

```text
old: запись удалена
oldWithImage: превью удалено, картинка есть
fresh: превью есть, картинка нет
```

Метод не тронул свежую запись, а у старой записи с картинкой удалил только копию.

## Смотрите также

- [FilePreviewTable::deleteOldAgent](delete-old-agent.md)
- [FilePreviewTable](index.md)
