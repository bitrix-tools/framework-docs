---
title: Получить путь элемента в архиве EntryInterface::getPath
description: Метод EntryInterface::getPath возвращает путь файла или каталога внутри zip-архива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryInterface::getPath` возвращает путь элемента внутри архива. Архив ставит путь последним значением в строку списка файлов.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\Zip\EntryInterface`:

```php
public function getPath(): string;
```

## Возвращаемое значение

Метод возвращает строку с путем, например `docs/units.csv`. Отделяйте каталоги в пути символом `/`. Отдельный элемент для каталога `docs` не нужен.

| Класс | Что возвращает метод |
| --- | --- |
| [FileEntry](../file-entry/get-path.md) | Путь, который передали в конструктор |
| [DirectoryEntry](../directory-entry/get-path.md) | Путь, который передали в метод `createEmptyDirectory` |

## Что должна сделать реализация {#contract}

- Убрать из пути переводы строк. Архив записывает путь без кодирования, и текст после перевода строки станет отдельной строкой списка файлов.
- Вернуть разные пути для разных элементов. Архив не проверяет, что пути не повторяются.

Пробелы и кириллицу в пути кодировать не нужно.

## Примеры

**Пример.** Элемент строит путь из названия, которое ввел пользователь, и заменяет переводы строк пробелами. Название содержит перевод строки:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoTitleEntry implements EntryInterface
{
    public function __construct(private readonly string $title)
    {
    }

    public function getPath(): string
    {
        return 'docs/' . str_replace(["\r", "\n"], ' ', $this->title) . '.csv';
    }

    public function getSize(): int
    {
        return 23;
    }

    public function getServerRelativeUrl(): string
    {
        return '/upload/demo_api/units.csv';
    }

    public function getCrc32(): string
    {
        return '';
    }
}

echo (new DemoTitleEntry("Units\nreport"))->getPath();
```

Код выведет `docs/Units report.csv`.

## Смотрите также

- [EntryInterface::getServerRelativeUrl](get-server-relative-url.md)
- [Как архив вызывает методы](index.md#calls)
