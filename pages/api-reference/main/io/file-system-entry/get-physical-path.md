---
title: Получить физический путь FileSystemEntry::getPhysicalPath
description: Метод getPhysicalPath переводит логический путь в кодировку файловой системы и запоминает результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает путь в кодировке файловой системы. Логический путь метод переводит методом `Path::convertLogicalToPhysical`. Передавайте этот путь во встроенные функции PHP для работы с файлами.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getPhysicalPath()
```

## Возвращаемое значение

Возвращает `string` — путь, пригодный для функций файловой системы. Метод вычисляет путь при первом вызове и запоминает его до вызова [rename](rename.md).

## Примеры

**Пример.** Код выводит физический путь файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->getPhysicalPath();
```

Результат — путь в кодировке файловой системы, например `/home/bitrix/www/upload/demo-units.txt`.

## Смотрите также

- [FileSystemEntry::getPath](get-path.md)
- [FileSystemEntry::getDirectory](get-directory.md)
