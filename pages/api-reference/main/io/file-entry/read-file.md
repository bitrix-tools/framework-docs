---
title: Вывести содержимое FileEntry::readFile
description: Абстрактный метод readFile выводит содержимое файла в поток вывода; реализация File использует readfile.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод выводит содержимое файла в поток вывода. В базовом классе метод абстрактный, реализация в ядре одна — `File::readFile`.

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
abstract public function readFile();
```

## Возвращаемое значение

`File::readFile` возвращает `int` — число выведенных байтов, или `false` при ошибке. Содержимое файла уходит в текущий поток вывода.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Файла по пути нет |

## Примеры

**Пример.** Код выводит содержимое файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
$file->readFile();
```

Результат — содержимое файла в выводе, метод возвращает число байтов.

## Смотрите также

- [FileEntry::getContents](get-contents.md)
- [FileSystemEntry::getPhysicalPath](../file-system-entry/get-physical-path.md)
