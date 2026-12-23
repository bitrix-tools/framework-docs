---
title: Получить признак каталога DirectoryEntry::getServerRelativeUrl
description: Метод DirectoryEntry::getServerRelativeUrl возвращает строку @directory, которая в списке файлов zip-архива обозначает каталог.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DirectoryEntry::getServerRelativeUrl` возвращает признак каталога вместо адреса файла. Архив ставит это значение на место адреса в строке списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\DirectoryEntry`:

```php
public function getServerRelativeUrl(): string
```

## Возвращаемое значение

Метод всегда возвращает строку `@directory`. По этой строке модуль mod_zip отличает каталог от файла.

Не используйте значение как ссылку. Если код обходит элементы [EntryInterface](../entry-interface/index.md) и открывает файлы по адресу, пропускайте объекты `DirectoryEntry`.

## Примеры

**Пример.** Код создает элемент и выводит признак каталога:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\DirectoryEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$directory = DirectoryEntry::createEmptyDirectory('docs/empty/');

echo $directory->getServerRelativeUrl();
```

Код выведет `@directory`.

## Смотрите также

- [DirectoryEntry::getPath](get-path.md)
- [EntryInterface::getServerRelativeUrl](../entry-interface/get-server-relative-url.md)
- [Поддержка на сервере](index.md#server)
