---
title: EntryBuilder — создание элементов zip-архива ответа
description: Класс Bitrix\Main\Engine\Response\Zip\EntryBuilder создает элементы для ответа Archive — файлы из таблицы файлов и пустые каталоги. Для облачных файлов класс строит адрес, по которому их заберет веб-сервер.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\Zip`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntryBuilder` создает элементы для zip-архива [Archive](../archive/index.md). Элемент описывает, какой файл сайта положить в архив и под каким путем. Создайте объект конструктором без аргументов и вызовите нужный метод:

- [createFromFileId](create-from-file-id.md) — элемент-файл по ID в таблице файлов,
- [createFromFileArray](create-from-file-array.md) — элемент-файл по массиву описания файла, например из `CFile::GetFileArray`,
- [createEmptyDirectory](create-empty-directory.md) — пустой каталог.

Методы файлов возвращают объект [FileEntry](../file-entry/index.md), метод каталога — объект [Bitrix\Main\Engine\Response\Zip\DirectoryEntry](../directory-entry/index.md). Для файла, которого нет в таблице файлов, например из каталога `/upload/` без записи в таблице, создайте объект `FileEntry` конструктором.

Класс заменяет устаревший `Bitrix\Main\Engine\Response\Zip\ArchiveEntry`. Метод `ArchiveEntry::createFromFileId` отбирал файлы по модулю. В классе `EntryBuilder` такой проверки нет.

Класс финальный (`final`) — наследовать его нельзя.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект | |
| [createEmptyDirectory](create-empty-directory.md) | Создает элемент — пустой каталог | |
| [createFromFileArray](create-from-file-array.md) | Создает элемент-файл по массиву описания файла | |
| [createFromFileId](create-from-file-id.md) | Создает элемент-файл по ID в таблице файлов | |

## Облачные файлы {#clouds}

У файла в облачном хранилище ключ `HANDLER_ID` в описании файла непустой. Ключ `SRC` такого файла содержит полный адрес в хранилище, например `https://bucket.example.ru/upload/units.csv`. Веб-сервер с модулем mod_zip берет файлы по адресам от корня сайта, поэтому для облачного файла класс строит локальный адрес:

1. Заменяет `https://` или `http://` в начале адреса на `https.` или `http.`.
2. Ставит перед адресом префикс из настройки `bx_cloud_upload` модуля `main`. По умолчанию — `/upload/bx_cloud_upload/`.

Получится адрес `/upload/bx_cloud_upload/https.bucket.example.ru/upload/units.csv`. Чтобы файл попал в архив, nginx должен отдавать такие адреса из облачного хранилища. Подробнее — в разделе [Что нужно на сервере](../archive/index.md#server) страницы `Archive`.

Класс кодирует адрес любого файла, облачного или нет, методом [Uri::urnEncode](../../../../web/uri/urn-encode.md). Пробелы и кириллица в адресе становятся последовательностями вида `%20`. Символ `/` остается как есть.

## Ошибки {#errors}

Методы класса не выбрасывают своих исключений.

- Метод [createFromFileId](create-from-file-id.md) возвращает `null`, если файла с таким ID нет или ID не положительное число.
- Если в массиве для метода [createFromFileArray](create-from-file-array.md) нет ключа `ORIGINAL_NAME`, а путь в архиве не передали, PHP выбрасывает `TypeError`. Метод не проверяет массив.
- Метод [createEmptyDirectory](create-empty-directory.md) принимает любой путь.

Методы не проверяют права пользователя на файл. Проверьте их в действии до вызова.

## Примеры

**Пример.** Код создает элемент по ID файла под путем `docs/units.csv`, элемент для файла, которого нет, и пустой каталог. Для примера код сохраняет файл через `CFile` и удаляет его в конце:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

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
    $builder = new EntryBuilder();

    $file = $builder->createFromFileId($fileId, 'docs/units.csv');
    echo get_class($file) . ' ' . $file->getPath() . ' ' . $file->getSize() . PHP_EOL;

    var_dump($builder->createFromFileId(999999999));

    $directory = $builder->createEmptyDirectory('docs/empty/');
    echo get_class($directory) . ' ' . $directory->getPath();
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет:

```text
Bitrix\Main\Engine\Response\Zip\FileEntry docs/units.csv 23
NULL
Bitrix\Main\Engine\Response\Zip\DirectoryEntry docs/empty/
```

## Смотрите также

- [Archive](../archive/index.md)
- [FileEntry](../file-entry/index.md)
- [Request и Response](../../../../../../framework/request-response.md#response-zip)
