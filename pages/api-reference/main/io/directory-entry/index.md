---
title: DirectoryEntry — общая основа каталога
description: Абстрактный класс Bitrix\Main\IO\DirectoryEntry задает контракт каталога — создание, содержимое и подкаталоги.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\IO`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `DirectoryEntry` — абстрактная основа каталога. Напрямую его не создают. Он задает контракт создания каталога, чтения содержимого и создания подкаталогов. Готовая реализация в ядре одна — `Bitrix\Main\IO\Directory`. Для работы с каталогом создайте объект `Directory` и передайте конструктору полный путь на диске. У класса `Directory` есть статические методы для однократных операций — `createDirectory`, `deleteDirectory` и `isDirectoryExists`.

Наследуйте класс, если нужен свой тип каталога. Наследник реализует методы `getChildren` и `createSubdirectory`, а также абстрактные методы [FileSystemEntry](../file-system-entry/index.md) — `isExists`, `markWritable` и `delete`. Метод `create` уже реализован и создает недостающие каталоги по цепочке. Путь, имя, время изменения, права и переименование класс получает от `FileSystemEntry`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [create](create.md) | Создает каталог вместе с недостающими родительскими каталогами | |
| [getChildren](get-children.md) | Возвращает содержимое каталога | |
| [createSubdirectory](create-subdirectory.md) | Создает подкаталог | |

## Конструктор

Конструктор `__construct($path, $siteId = null)` передает аргументы конструктору [FileSystemEntry](../file-system-entry/index.md). Он принимает полный путь на диске и идентификатор сайта и приводит путь к единому виду.

Конструктор выбрасывает `Bitrix\Main\IO\InvalidPathException`, если путь пустой, не строка, содержит нулевой байт или через `..` поднимается выше начала пути.

## Наследование

Класс наследует [FileSystemEntry](../file-system-entry/index.md). От класса наследует `Directory`.

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [isDirectory](../file-system-entry/is-directory.md) | Всегда возвращает `true` |
| [isFile](../file-system-entry/is-file.md) | Всегда возвращает `false`. Каталог не является файлом |
| [isLink](../file-system-entry/is-link.md) | Всегда возвращает `false` |

### Унаследованные методы

Методы работают как в [FileSystemEntry](../file-system-entry/index.md):

- путь и имя — [getPath](../file-system-entry/get-path.md), [getPhysicalPath](../file-system-entry/get-physical-path.md), [getName](../file-system-entry/get-name.md), [getDirectoryName](../file-system-entry/get-directory-name.md), [getDirectory](../file-system-entry/get-directory.md), [isSystem](../file-system-entry/is-system.md),
- время и права — [getCreationTime](../file-system-entry/get-creation-time.md), [getModificationTime](../file-system-entry/get-modification-time.md), [getLastAccessTime](../file-system-entry/get-last-access-time.md), [getPermissions](../file-system-entry/get-permissions.md),
- переименование — [rename](../file-system-entry/rename.md).

## Смотрите также

- [FileSystemEntry](../file-system-entry/index.md)
- [File](../file/index.md)
