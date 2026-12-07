---
title: FileEntry — общая основа файла
description: Абстрактный класс Bitrix\Main\IO\FileEntry задает контракт файла — расширение, чтение, запись, размер и права.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\IO`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileEntry` — абстрактная основа файла. Напрямую его не создают. Он задает контракт чтения, записи, размера и прав, а также сообщает, что запись является файлом. Готовая реализация в ядре одна — [File](../file/index.md). Для работы с файлом создайте объект `Bitrix\Main\IO\File` и передайте конструктору полный путь на диске.

Наследуйте класс, если нужен свой тип файла. Наследник реализует методы `getContents`, `putContents`, `getSize`, `isWritable`, `isReadable` и `readFile`, а также абстрактные методы [FileSystemEntry](../file-system-entry/index.md) — `isExists`, `markWritable` и `delete`. Путь, имя, время изменения, права и переименование класс получает от `FileSystemEntry`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getExtension](get-extension.md) | Возвращает расширение файла | |
| [getContents](get-contents.md) | Возвращает содержимое файла | |
| [putContents](put-contents.md) | Записывает данные в файл | |
| [getSize](get-size.md) | Возвращает размер файла в байтах | |
| [isWritable](is-writable.md) | Проверяет право на запись | |
| [isReadable](is-readable.md) | Проверяет право на чтение | |
| [readFile](read-file.md) | Выводит содержимое файла | |

## Конструктор

Конструктор `__construct($path, $siteId = null)` передает аргументы конструктору [FileSystemEntry](../file-system-entry/index.md). Он принимает полный путь на диске и идентификатор сайта и приводит путь к единому виду.

Конструктор выбрасывает `Bitrix\Main\IO\InvalidPathException`, если путь пустой, не строка, содержит нулевой байт или через `..` поднимается выше начала пути.

## Наследование

Класс наследует [FileSystemEntry](../file-system-entry/index.md). От класса наследует [File](../file/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [isDirectory](../file-system-entry/is-directory.md) | Всегда возвращает `false`. Файл не является каталогом |
| [isFile](../file-system-entry/is-file.md) | Всегда возвращает `true` |
| [isLink](../file-system-entry/is-link.md) | Всегда возвращает `false` |

### Унаследованные методы

Методы работают как в [FileSystemEntry](../file-system-entry/index.md):

- путь и имя — [getPath](../file-system-entry/get-path.md), [getPhysicalPath](../file-system-entry/get-physical-path.md), [getName](../file-system-entry/get-name.md), [getDirectoryName](../file-system-entry/get-directory-name.md), [getDirectory](../file-system-entry/get-directory.md), [isSystem](../file-system-entry/is-system.md),
- время и права — [getCreationTime](../file-system-entry/get-creation-time.md), [getModificationTime](../file-system-entry/get-modification-time.md), [getLastAccessTime](../file-system-entry/get-last-access-time.md), [getPermissions](../file-system-entry/get-permissions.md),
- переименование — [rename](../file-system-entry/rename.md).

## Смотрите также

- [File](../file/index.md)
- [FileSystemEntry](../file-system-entry/index.md)
