---
title: Получить размер FileEntry::getSize
description: Абстрактный метод getSize возвращает размер файла в байтах; на 32-битном PHP реализация считает размер через поток.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает размер файла в байтах. В базовом классе метод абстрактный, реализация в ядре одна — `File::getSize`.

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
abstract public function getSize();
```

## Возвращаемое значение

`File::getSize` возвращает `int` — результат функции PHP `filesize`. Если функция не смогла получить размер, метод возвращает `false`.

На 32-битном PHP с включенной настройкой `large_files_32bit_support` метод открывает файл на чтение и возвращает `float`. Если перейти в конец файла не удалось, метод возвращает `0`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Файла по пути нет |
| `Bitrix\Main\IO\FileOpenException` | На 32-битном PHP не удалось открыть файл для подсчета размера |

## Примеры

**Пример.** Код выводит размер файла в байтах:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->getSize();
```

Результат — `10` для файла с содержимым `demo-units`.

## Смотрите также

- [FileEntry::getExtension](get-extension.md)
- [FileSystemEntry::getModificationTime](../file-system-entry/get-modification-time.md)
