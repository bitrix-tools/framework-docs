---
title: Получить размер DirectoryEntry::getSize
description: Метод DirectoryEntry::getSize возвращает размер пустого каталога для списка файлов zip-архива — всегда 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DirectoryEntry::getSize` возвращает размер элемента. Архив ставит размер вторым значением в строку списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\DirectoryEntry`:

```php
public function getSize(): int
```

## Возвращаемое значение

Метод всегда возвращает `0`, потому что у пустого каталога нет содержимого.

## Примеры

**Пример.** Код создает элемент и выводит его размер:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\DirectoryEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$directory = DirectoryEntry::createEmptyDirectory('docs/empty/');

var_dump($directory->getSize());
```

Код выведет `int(0)`.

## Смотрите также

- [DirectoryEntry::getCrc32](get-crc32.md)
- [EntryInterface::getSize](../entry-interface/get-size.md)
