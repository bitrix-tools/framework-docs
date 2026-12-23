---
title: EntryInterface — элемент zip-архива ответа
description: 'Интерфейс Bitrix\Main\Engine\Response\Zip\EntryInterface описывает элемент ответа Archive — путь в архиве, размер, адрес на сервере и контрольную сумму CRC32.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\Zip`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `EntryInterface` описывает элемент zip-архива [Archive](../archive/index.md). Архив получает у элемента четыре значения и строит из них строку списка файлов для модуля mod_zip.

Для файлов сайта и пустых каталогов есть готовые классы. Класс [EntryBuilder](../entry-builder/index.md) создает их объекты. Реализуйте интерфейс в своем классе, если данные о файле лежат в другом месте, например в таблице вашего модуля с готовыми контрольными суммами.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getPath](get-path.md) | Возвращает путь элемента в архиве | |
| [getSize](get-size.md) | Возвращает размер файла в байтах | |
| [getServerRelativeUrl](get-server-relative-url.md) | Возвращает адрес файла от корня сайта | |
| [getCrc32](get-crc32.md) | Возвращает контрольную сумму CRC32 | |

## Готовые реализации {#implementations}

| Класс | Назначение |
| --- | --- |
| [FileEntry](../file-entry/index.md) | Файл сайта |
| [DirectoryEntry](../directory-entry/index.md) | Пустой каталог |

Устаревший класс `Bitrix\Main\Engine\Response\Zip\ArchiveEntry` не реализует интерфейс. Метод [Archive::addEntry](../archive/add-entry.md) принимает и объекты этого класса.

## Как архив вызывает методы {#calls}

Метод [Archive::addEntry](../archive/add-entry.md) только запоминает объект. Архив вызывает методы элемента при отправке ответа и записывает в тело ответа список файлов, по строке на элемент:

```text
<getCrc32> <getSize> <getServerRelativeUrl> <getPath>
```

Архив не проверяет значения и не кодирует их. Поэтому реализация должна сама подготовить каждое значение:

- закодировать адрес, чтобы в нем не было пробелов,
- убрать из пути переводы строк,
- вернуть размер, который совпадает с размером файла.

{% note warning "" %}

Не берите адрес файла из запроса пользователя. Веб-сервер заберет файл по любому адресу, который вернул элемент.

Не вставляйте в путь название от пользователя без обработки — текст после перевода строки станет новой строкой списка файлов с произвольным адресом.

{% endnote %}

Архив также не проверяет права на файл. Проверьте их в действии контроллера до вызова `addEntry`.

## Примеры

**Пример.** Класс `DemoReportEntry` берет данные файла из массива, например из строки таблицы вашего модуля. Код добавляет элемент в архив и собирает из его значений строку списка файлов — так же, как это делает архив при отправке:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\EntryInterface;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoReportEntry implements EntryInterface
{
    public function __construct(private readonly array $row)
    {
    }

    public function getPath(): string
    {
        // Перевод строки в пути разорвал бы строку списка файлов
        return 'reports/' . str_replace(["\r", "\n"], ' ', $this->row['title']) . '.csv';
    }

    public function getSize(): int
    {
        return (int)$this->row['size'];
    }

    public function getServerRelativeUrl(): string
    {
        return Uri::urnEncode('/upload/demo_api/' . $this->row['file']);
    }

    public function getCrc32(): string
    {
        return $this->row['crc32'] ?? '';
    }
}

$entry = new DemoReportEntry([
    'title' => 'Units report',
    'file' => 'units report.csv',
    'size' => 23,
    'crc32' => '9c3c2ede',
]);

$archive = new Archive('reports.zip');
$archive->addEntry($entry);
var_dump($archive->isEmpty());

echo $entry->getCrc32() . ' '
    . $entry->getSize() . ' '
    . $entry->getServerRelativeUrl() . ' '
    . $entry->getPath();
```

Код выведет:

```text
bool(false)
9c3c2ede 23 /upload/demo_api/units%20report.csv reports/Units report.csv
```

## Смотрите также

- [Archive](../archive/index.md)
- [EntryBuilder](../entry-builder/index.md)
- [Zip-архив](../../../../../../framework/request-response.md#response-zip)
