---
title: Получить путь каталога в архиве DirectoryEntry::getPath
description: Метод DirectoryEntry::getPath возвращает путь пустого каталога внутри zip-архива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DirectoryEntry::getPath` возвращает путь каталога внутри архива. Архив ставит путь последним значением в строку списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\DirectoryEntry`:

```php
public function getPath(): string
```

## Возвращаемое значение

Метод возвращает путь, который передали в метод [createEmptyDirectory](create-empty-directory.md), без изменений.

## Примеры

**Пример.** Код создает элемент и выводит его путь:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\DirectoryEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$directory = DirectoryEntry::createEmptyDirectory('docs/empty/');

echo $directory->getPath();
```

Код выведет `docs/empty/`.

## Смотрите также

- [DirectoryEntry::createEmptyDirectory](create-empty-directory.md)
- [EntryInterface::getPath](../entry-interface/get-path.md)
