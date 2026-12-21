---
title: Создать элемент-файл FileEntry::__construct
description: Конструктор FileEntry::__construct создает элемент-файл для zip-архива ответа по пути в архиве, адресу файла, размеру и контрольной сумме.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `FileEntry::__construct` создает элемент архива [Archive](../archive/index.md) по готовым значениям. Используйте его для файла, которого нет в таблице файлов. Для файла из таблицы файлов используйте метод [EntryBuilder::createFromFileId](../entry-builder/create-from-file-id.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\FileEntry`:

```php
public function __construct(string $path, string $serverRelativeUrl, int $size, string $crc32 = '-')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает путь файла в архиве, например `price/price.csv` |
| serverRelativeUrl\* | `string` | Задает адрес файла от корня сайта, например `/upload/demo_api_price.csv`. Веб-сервер заберет файл по этому адресу |
| size\* | `int` | Задает размер файла в байтах |
| crc32 | `string` | Задает контрольную сумму CRC32 в шестнадцатеричном виде, например результат `hash_file('crc32b', $path)`. По умолчанию — `-`, то есть контрольная сумма неизвестна |

## Особенности

- Конструктор сохраняет значения как есть. Он не проверяет, есть ли файл и совпадает ли размер.
- Конструктор не кодирует адрес и не меняет путь в архиве. Если в адресе есть пробелы или кириллица, закодируйте его методом [Uri::urnEncode](../../../../web/uri/urn-encode.md), как это делает класс `EntryBuilder`. В пути в архиве кириллица и пробелы допустимы, например `Цены май/price.csv`.
- Если вместо контрольной суммы передать пустую строку, архив поставит в список `-`.

## Примеры

**Пример.** Код создает элемент для файла с кириллицей в имени. Код кодирует адрес и оставляет путь в архиве как есть:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\FileEntry;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entry = new FileEntry('Цены/май.csv', Uri::urnEncode('/upload/demo_api/май.csv'), 120);

echo $entry->getPath() . PHP_EOL;
echo $entry->getServerRelativeUrl() . PHP_EOL;
echo $entry->getSize() . ' ' . $entry->getCrc32();
```

Код выведет:

```text
Цены/май.csv
/upload/demo_api/%D0%BC%D0%B0%D0%B9.csv
120 -
```

## Смотрите также

- [FileEntry](index.md)
- [EntryBuilder::createFromFileArray](../entry-builder/create-from-file-array.md)
- [Archive::addEntry](../archive/add-entry.md)
