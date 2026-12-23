---
title: Получить контрольную сумму DirectoryEntry::getCrc32
description: Метод DirectoryEntry::getCrc32 возвращает контрольную сумму пустого каталога для списка файлов zip-архива — всегда 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DirectoryEntry::getCrc32` возвращает контрольную сумму элемента. Архив ставит ее первым значением в строку списка файлов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\DirectoryEntry`:

```php
public function getCrc32(): string
```

## Возвращаемое значение

Метод всегда возвращает строку `0`.

## Примеры

**Пример.** Код создает элемент и выводит его контрольную сумму:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\DirectoryEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$directory = DirectoryEntry::createEmptyDirectory('docs/empty/');

var_dump($directory->getCrc32());
```

Код выведет `string(1) "0"`.

## Смотрите также

- [DirectoryEntry::getSize](get-size.md)
- [EntryInterface::getCrc32](../entry-interface/get-crc32.md)
