---
title: Получить описание файла BFile::getFile
description: Метод BFile::getFile возвращает массив описания файла, который отдаст ответ, — в формате CFile::GetFileArray.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BFile::getFile` возвращает массив описания файла, который отдаст ответ. Это массив, переданный в [createByFileData](create-by-file-data.md), или результат `CFile::GetFileArray` для [createByFileId](create-by-file-id.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\BFile`:

```php
public function getFile()
```

## Возвращаемое значение

Метод возвращает массив без изменений. Для файла из `CFile::GetFileArray` в нем есть ключи `ID`, `ORIGINAL_NAME`, `CONTENT_TYPE`, `FILE_SIZE`, `SRC` и другие поля таблицы файлов.

Имя для скачивания не попадает в массив. Это имя возвращает унаследованный метод `getName`.

## Примеры

**Пример.** Код создает ответ с именем `units.csv` и выводит исходное имя и размер файла:

```php
<?php
use Bitrix\Main\Engine\Response\BFile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fileId = \CFile::SaveFile(
    [
        'name' => 'demo_api_units.csv',
        'type' => 'text/csv',
        'content' => "code;title\nkg;Kilogram\n",
        'MODULE_ID' => 'main',
    ],
    'demo_api'
);

try
{
    $file = BFile::createByFileId($fileId, 'units.csv')->getFile();

    echo $file['ORIGINAL_NAME'] . ' ' . $file['FILE_SIZE'];
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет `demo_api_units.csv 23`.

## Смотрите также

- [BFile::createByFileId](create-by-file-id.md)
- [BFile::createByFileData](create-by-file-data.md)
