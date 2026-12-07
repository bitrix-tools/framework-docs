---
title: Прочитать содержимое FileEntry::getContents
description: Абстрактный метод getContents возвращает содержимое файла строкой; реализация File читает файл целиком.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает содержимое файла. В базовом классе метод абстрактный, реализация в ядре одна — `File::getContents` в классе [File](../file/index.md).

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
abstract public function getContents();
```

## Возвращаемое значение

`File::getContents` возвращает `string` — все содержимое файла. Если прочитать существующий файл не удалось, возвращает `false`.

Файл читается целиком в память.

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
echo $file->getContents();
```

Результат — содержимое файла строкой.

**Пример.** Если файла нет, метод выбрасывает исключение:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\IO\FileNotFoundException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/missing-units.txt');

try
{
    echo $file->getContents();
}
catch (FileNotFoundException $e)
{
    echo 'File not found';
}
```

Результат — `File not found`.

## Смотрите также

- [FileEntry::putContents](put-contents.md)
- [File::getFileContents](../file/get-file-contents.md)
