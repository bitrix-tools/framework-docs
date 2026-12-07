---
title: Проверить, каталог ли это FileSystemEntry::isDirectory
description: Абстрактный метод isDirectory сообщает, является ли запись каталогом; реализации возвращают постоянное значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сообщает, является ли запись каталогом. В базовом классе метод абстрактный, реализации возвращают постоянное значение.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
abstract public function isDirectory();
```

## Возвращаемое значение

Возвращает `bool`.

| Реализация | Значение |
| --- | --- |
| `FileEntry::isDirectory`, наследует `File` | `false` |
| `DirectoryEntry::isDirectory`, наследует `Directory` | `true` |

Метод не обращается к диску. Значение зависит от класса объекта, а не от того, что лежит по пути.

## Примеры

**Пример.** Код проверяет объект файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isDirectory()); // false
```

Результат — `false`.

## Смотрите также

- [FileSystemEntry::isFile](is-file.md)
- [FileSystemEntry::isExists](is-exists.md)
