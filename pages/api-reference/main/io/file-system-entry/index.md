---
title: FileSystemEntry — общая основа файла и каталога
description: Абстрактный класс Bitrix\Main\IO\FileSystemEntry задает общий контракт для файла и каталога — путь, имя, время изменения, права, удаление и переименование.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\IO`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileSystemEntry` — абстрактная основа классов [File](../file/index.md) и `Directory`. Напрямую его не создают. Он задает общий контракт записи файловой системы — нормализованный путь, имя, каталог, время изменения, права, удаление и переименование.

Наследуйте класс, если нужен свой тип записи файловой системы. Наследник реализует абстрактные методы `isExists`, `isDirectory`, `isFile`, `isLink`, `markWritable` и `delete`.

В классическом ядре аналог — устаревший класс `CBXVirtualFileBase` с наследниками `CBXVirtualFile` и `CBXVirtualDirectory`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [isSystem](is-system.md) | Проверяет, ведет ли путь в служебный каталог Битрикса | |
| [getName](get-name.md) | Возвращает имя записи без каталога | |
| [getDirectoryName](get-directory-name.md) | Возвращает путь каталога без имени записи | |
| [getPath](get-path.md) | Возвращает нормализованный логический путь | |
| [getDirectory](get-directory.md) | Возвращает объект каталога, в котором лежит запись | |
| [getCreationTime](get-creation-time.md) | Возвращает время из функции PHP `filectime` | |
| [getLastAccessTime](get-last-access-time.md) | Возвращает время последнего доступа | |
| [getModificationTime](get-modification-time.md) | Возвращает время изменения | |
| [isExists](is-exists.md) | Проверяет, существует ли запись | |
| [isDirectory](is-directory.md) | Проверяет, является ли запись каталогом | |
| [isFile](is-file.md) | Проверяет, является ли запись файлом | |
| [isLink](is-link.md) | Проверяет, является ли запись символической ссылкой | |
| [markWritable](mark-writable.md) | Устанавливает права на запись | |
| [getPermissions](get-permissions.md) | Возвращает права доступа | |
| [delete](delete.md) | Удаляет запись | |
| [getPhysicalPath](get-physical-path.md) | Возвращает путь в кодировке файловой системы | |
| [rename](rename.md) | Переименовывает или перемещает запись | |

## Конструктор

Конструктор `__construct($path, $siteId = null)` принимает полный путь на диске и идентификатор сайта. Конструктор приводит путь к единому виду методом [Path::normalize](../path/index.md).

Конструктор выбрасывает `Bitrix\Main\IO\InvalidPathException`, если путь пустой, не строка, содержит нулевой байт или через `..` поднимается выше начала пути.

Идентификатор сайта нужен методу [isSystem](is-system.md). По нему выбирается корень сайта.

## Наследование

Класс не наследует других классов. От него наследуют [FileEntry](../file-entry/index.md) и [DirectoryEntry](../directory-entry/index.md), а через них — [File](../file/index.md) и `Directory`.

| Реализация | Что добавляет |
| --- | --- |
| [File](../file/index.md) | Работа с файлом — чтение, запись, размер, права, поток |
| `Directory` | Работа с каталогом — содержимое, создание подкаталогов |

## Смотрите также

- [FileEntry](../file-entry/index.md)
- [DirectoryEntry](../directory-entry/index.md)
- [File](../file/index.md)
- [Path](../path/index.md)
