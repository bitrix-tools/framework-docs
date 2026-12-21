---
title: Получить адрес файла на сервере FileEntry::getServerRelativeUrl
description: Метод FileEntry::getServerRelativeUrl возвращает адрес файла от корня сайта, по которому веб-сервер заберет файл в zip-архив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileEntry::getServerRelativeUrl` возвращает адрес файла от корня сайта. Архив ставит адрес третьим значением в строку списка файлов, и модуль mod_zip забирает файл по этому адресу.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\FileEntry`:

```php
public function getServerRelativeUrl(): string
```

## Возвращаемое значение

Метод возвращает адрес, который передали в конструктор. Класс [EntryBuilder](../entry-builder/index.md) кодирует адрес своих элементов методом [Uri::urnEncode](../../../../web/uri/urn-encode.md). Для облачного файла это локальный адрес вида `/upload/bx_cloud_upload/https.<хост>/<путь>`. Подробнее — в разделе [Облачные файлы](../entry-builder/index.md#clouds) страницы `EntryBuilder`.

## Примеры

**Пример.** Код создает элемент по ID файла и выводит его адрес. Адрес содержит случайный каталог, поэтому код проверяет только его начало и конец. Для примера код сохраняет файл через `CFile` и удаляет его в конце:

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
    $url = (new EntryBuilder())->createFromFileId($fileId)->getServerRelativeUrl();

    var_dump(str_starts_with($url, '/upload/demo_api/'), str_ends_with($url, '/demo_api_units.csv'));
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет `bool(true)` и `bool(true)`.

## Смотрите также

- [FileEntry::getPath](get-path.md)
- [EntryBuilder::createFromFileArray](../entry-builder/create-from-file-array.md)
- [FileEntry](index.md)
