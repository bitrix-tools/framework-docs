---
title: Проверить, файл ли это FileSystemEntry::isFile
description: Абстрактный метод isFile сообщает, является ли запись файлом; реализации возвращают постоянное значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сообщает, является ли запись файлом. В базовом классе метод абстрактный, реализации возвращают постоянное значение.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
abstract public function isFile();
```

## Возвращаемое значение

Возвращает `bool`.

| Реализация | Значение |
| --- | --- |
| `FileEntry::isFile`, наследует `File` | `true` |
| `DirectoryEntry::isFile`, наследует `Directory` | `false` |

Метод не обращается к диску. Значение зависит от класса объекта, а не от того, что лежит по пути.

## Примеры

**Пример.** Код проверяет объект файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isFile()); // true
```

Результат — `true`.

## Смотрите также

- [FileSystemEntry::isDirectory](is-directory.md)
- [FileSystemEntry::isLink](is-link.md)
