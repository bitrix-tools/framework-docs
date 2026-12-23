---
title: Получить адрес файла на сервере EntryInterface::getServerRelativeUrl
description: Метод EntryInterface::getServerRelativeUrl возвращает адрес от корня сайта, по которому веб-сервер заберет файл в zip-архив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryInterface::getServerRelativeUrl` возвращает адрес файла от корня сайта. Архив ставит адрес третьим значением в строку списка файлов, и модуль mod_zip забирает файл по этому адресу.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\Zip\EntryInterface`:

```php
public function getServerRelativeUrl(): string;
```

## Возвращаемое значение

Метод возвращает строку с адресом, например `/upload/demo_api/units.csv`.

| Класс | Что возвращает метод |
| --- | --- |
| [FileEntry](../file-entry/get-server-relative-url.md) | Адрес, который передали в конструктор |
| [DirectoryEntry](../directory-entry/get-server-relative-url.md) | Всегда `@directory` — признак каталога вместо адреса |

## Что должна сделать реализация {#contract}

- Вернуть адрес, который начинается с `/` и не содержит домен.
- Закодировать адрес методом [Uri::urnEncode](../../../../web/uri/urn-encode.md). Архив разделяет значения в строке списка пробелами, поэтому пробел в адресе нарушит формат.
- Вернуть адрес, по которому веб-сервер сам отдает файл. Для файлов в облачном хранилище создавайте элементы через [EntryBuilder](../entry-builder/index.md#clouds) — класс строит для таких файлов локальный адрес.

Не берите адрес из запроса пользователя. Веб-сервер заберет файл по любому адресу, который вернул метод.

## Примеры

**Пример.** Элемент хранит имя файла с пробелом и кодирует адрес:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryInterface;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoFileEntry implements EntryInterface
{
    public function __construct(private readonly string $fileName)
    {
    }

    public function getPath(): string
    {
        return $this->fileName;
    }

    public function getSize(): int
    {
        return 23;
    }

    public function getServerRelativeUrl(): string
    {
        return Uri::urnEncode('/upload/demo_api/' . $this->fileName);
    }

    public function getCrc32(): string
    {
        return '';
    }
}

$entry = new DemoFileEntry('units report.csv');

echo $entry->getServerRelativeUrl() . PHP_EOL;
echo $entry->getPath();
```

Код выведет:

```text
/upload/demo_api/units%20report.csv
units report.csv
```

## Смотрите также

- [EntryInterface::getPath](get-path.md)
- [Uri::urnEncode](../../../../web/uri/urn-encode.md)
- [Что нужно на сервере](../archive/index.md#server)
