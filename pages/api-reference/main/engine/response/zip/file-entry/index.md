---
title: FileEntry — файл в zip-архиве ответа
description: Класс Bitrix\Main\Engine\Response\Zip\FileEntry описывает файл для ответа Archive — путь в архиве, адрес на сервере, размер и контрольную сумму.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\Zip`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileEntry` описывает один файл в zip-архиве [Archive](../archive/index.md). Объект хранит четыре значения, из которых архив строит строку списка файлов для модуля mod_zip:

- путь файла в архиве,
- адрес файла от корня сайта, по которому веб-сервер его заберет,
- размер в байтах,
- контрольную сумму CRC32.

Для файла из таблицы файлов создайте объект методами класса [EntryBuilder](../entry-builder/index.md). Конструктор `FileEntry` нужен для файла, которого нет в таблице файлов, например для файла из каталога `/upload/`, записанного напрямую. Конструктор не проверяет значения, поэтому путь, адрес, размер и контрольную сумму подготовьте сами.

Класс реализует интерфейс [Bitrix\Main\Engine\Response\Zip\EntryInterface](../entry-interface/index.md). Чтобы описать элемент по-своему, например брать значения из своей таблицы, реализуйте этот интерфейс в своем классе.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает элемент-файл | |
| [getPath](get-path.md) | Возвращает путь файла в архиве | |
| [getSize](get-size.md) | Возвращает размер файла | |
| [getServerRelativeUrl](get-server-relative-url.md) | Возвращает адрес файла от корня сайта | |
| [getCrc32](get-crc32.md) | Возвращает контрольную сумму CRC32 | |

## Примеры

**Пример.** Код описывает файл из каталога `/upload/` без записи в таблице файлов и добавляет его в архив. Код считает размер и контрольную сумму по файлу и кодирует адрес методом [Uri::urnEncode](../../../../web/uri/urn-encode.md). Для примера код создает временный файл и удаляет его в конце:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\FileEntry;
use Bitrix\Main\IO\File;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = '/upload/demo_api_price.csv';
$file = new File(Application::getDocumentRoot() . $url);
$file->putContents("code;price\nkg;100\n");

try
{
    $entry = new FileEntry(
        'price/price.csv',
        Uri::urnEncode($url),
        $file->getSize(),
        hash_file('crc32b', $file->getPath())
    );

    $archive = new Archive('price.zip');
    $archive->addEntry($entry);

    echo $entry->getCrc32() . ' '
        . $entry->getSize() . ' '
        . $entry->getServerRelativeUrl() . ' '
        . $entry->getPath();
}
finally
{
    $file->delete();
}
```

Код выведет `5a305c44 18 /upload/demo_api_price.csv price/price.csv`.

Это строка, которую архив передаст в списке файлов. Чтобы клиент получил архив, файл должен существовать в момент отправки ответа, потому что веб-сервер читает его при сборке архива.

## Смотрите также

- [Archive](../archive/index.md)
- [EntryBuilder](../entry-builder/index.md)
