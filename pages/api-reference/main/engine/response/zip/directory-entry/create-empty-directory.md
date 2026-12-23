---
title: Создать пустой каталог DirectoryEntry::createEmptyDirectory
description: Метод DirectoryEntry::createEmptyDirectory создает элемент zip-архива ответа — пустой каталог с заданным путем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DirectoryEntry::createEmptyDirectory` создает элемент архива — пустой каталог. Добавьте элемент в архив методом [Archive::addEntry](../archive/add-entry.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\DirectoryEntry`:

```php
public static function createEmptyDirectory(string $path): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает путь каталога в архиве, например `docs/empty/`. Ставьте `/` в конце пути — [зачем нужен символ](index.md#server) |

## Возвращаемое значение

Метод возвращает объект `DirectoryEntry`.

## Особенности

- Метод не создает каталог на диске и не проверяет, есть ли он на сервере.
- Метод не проверяет путь и принимает даже пустую строку. Если путь пустой, модуль mod_zip не примет список файлов, и клиент не получит архив.
- Если путь содержит название от пользователя, уберите из него переводы строк. Архив записывает путь в список файлов без кодирования.

## Примеры

**Пример.** Код создает элемент и добавляет его в архив:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\DirectoryEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$directory = DirectoryEntry::createEmptyDirectory('docs/empty/');

$archive = new Archive('docs.zip');
$archive->addEntry($directory);

echo $directory->getPath() . PHP_EOL;
var_dump($archive->isEmpty());
```

Код выведет:

```text
docs/empty/
bool(false)
```

## Смотрите также

- [EntryBuilder::createEmptyDirectory](../entry-builder/create-empty-directory.md)
- [Поддержка на сервере](index.md#server)
