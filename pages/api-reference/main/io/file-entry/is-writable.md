---
title: Проверить право на запись FileEntry::isWritable
description: Абстрактный метод isWritable проверяет, можно ли записать файл; реализация File использует is_writable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, можно ли записать файл. В базовом классе метод абстрактный, реализация в ядре одна — `File::isWritable`.

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
abstract public function isWritable();
```

## Возвращаемое значение

`File::isWritable` возвращает `bool` — результат функции `is_writable` для физического пути.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Файла по пути нет |

## Примеры

**Пример.** Код проверяет право на запись файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isWritable());
```

Результат — `bool(true)`, если файл доступен для записи.

## Смотрите также

- [FileEntry::isReadable](is-readable.md)
- [FileSystemEntry::markWritable](../file-system-entry/mark-writable.md)
