---
title: Получить размер файла FileEntry::getSize
description: Метод FileEntry::getSize возвращает размер файла в байтах, который архив передает в списке файлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileEntry::getSize` возвращает размер файла в байтах. Архив ставит размер вторым значением в строку списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\FileEntry`:

```php
public function getSize(): int
```

## Возвращаемое значение

Метод возвращает размер, который передали в конструктор. У элемента из [EntryBuilder](../entry-builder/index.md) это значение ключа `FILE_SIZE` из описания файла. Метод не сверяет размер с файлом на диске.

## Примеры

**Пример.** Код создает элемент по ID файла и выводит его размер. Для примера код сохраняет файл через `CFile` и удаляет его в конце:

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
    $entry = (new EntryBuilder())->createFromFileId($fileId);

    var_dump($entry->getSize());
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет `int(23)`.

## Смотрите также

- [FileEntry::getCrc32](get-crc32.md)
- [FileEntry](index.md)
