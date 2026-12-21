---
title: Получить путь файла в архиве FileEntry::getPath
description: Метод FileEntry::getPath возвращает путь, под которым файл попадет в zip-архив ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileEntry::getPath` возвращает путь файла в архиве, например `docs/units.csv`. Архив ставит этот путь последним значением в строку списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\FileEntry`:

```php
public function getPath(): string
```

## Возвращаемое значение

Метод возвращает путь, который передали в конструктор. У элемента из [EntryBuilder](../entry-builder/index.md) это аргумент `path` или исходное имя файла, если путь не передали.

## Примеры

**Пример.** Код создает элемент и выводит его путь в архиве:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\FileEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entry = new FileEntry('docs/units.csv', '/upload/demo_api/units.csv', 23);

echo $entry->getPath();
```

Код выведет `docs/units.csv`.

## Смотрите также

- [FileEntry::getServerRelativeUrl](get-server-relative-url.md)
- [FileEntry](index.md)
