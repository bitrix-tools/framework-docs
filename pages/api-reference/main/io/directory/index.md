---
title: Directory — работа с каталогом
description: Класс Bitrix\Main\IO\Directory создает, удаляет и очищает каталог на диске сервера и возвращает список его файлов и подкаталогов.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\IO`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Класс `Directory` работает с одним каталогом на диске сервера. Конструктор класса принимает полный путь к каталогу, например `Application::getDocumentRoot() . '/upload/demo_api_dir'`. Для однократной операции используйте статические методы [createDirectory](create-directory.md), [deleteDirectory](delete-directory.md) и [isDirectoryExists](is-directory-exists.md). Они создают объект сами.

Задачи с каталогом решают так:

- создать каталог вместе с недостающими родительскими — метод [createDirectory](create-directory.md),
- удалить каталог со всем содержимым — метод [deleteDirectory](delete-directory.md),
- получить список файлов и подкаталогов — метод `getChildren` объекта `Directory`,
- очистить каталог и оставить его на месте — метод `delete` у каждого элемента из `getChildren`.

Для одного файла используйте класс [File](../file/index.md), для операций со строкой пути — класс [Path](../path/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createDirectory](create-directory.md) | Создает каталог по пути вместе с недостающими родительскими | |
| [deleteDirectory](delete-directory.md) | Удаляет каталог по пути со всем содержимым | |
| [isDirectoryExists](is-directory-exists.md) | Проверяет, существует ли каталог по пути | |

## Наследование

Класс наследует [Bitrix\Main\IO\DirectoryEntry](../directory-entry/index.md), а `DirectoryEntry` наследует [Bitrix\Main\IO\FileSystemEntry](../file-system-entry/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct($path, $siteId = null)` | Принимает полный путь к каталогу. Выбрасывает `Bitrix\Main\IO\InvalidPathException`, если путь пустой, не строка, содержит нулевой байт или `..` поднимается выше начала пути. Параметр `siteId` задает сайт, корень которого метод `isSystem` использует для проверки системных путей |
| `isExists` | Возвращает `true`, если по пути есть каталог. Для файла возвращает `false`. Запоминает результат, пока код не создаст, не удалит или не переименует каталог через объект |
| `delete` | Удаляет каталог со всеми файлами и подкаталогами и возвращает `true`. Если каталога нет, возвращает `true` и ничего не удаляет. Если по пути файл или символическая ссылка, удаляет их. Если файл или каталог удалить не удалось, выбрасывает `Bitrix\Main\IO\FileDeleteException` |
| `getChildren` | Возвращает массив объектов `File` и `Directory` для файлов и подкаталогов первого уровня, без `.` и `..`. Порядок задает файловая система. Если каталога нет, выбрасывает `Bitrix\Main\IO\FileNotFoundException` |
| `createSubdirectory($name)` | Создает подкаталог с правами из константы `BX_DIR_PERMISSIONS` и возвращает объект `Directory`. Имя может содержать вложенный путь, например `a/b`. Если подкаталог уже есть, возвращает объект без изменений. Создает объект подкаталога без `siteId` |
| `markWritable` | Устанавливает каталогу права из константы `BX_DIR_PERMISSIONS`. Если каталога нет, выбрасывает `FileNotFoundException`. Не сообщает, если права сменить не удалось |

### Унаследованные методы

Метод [createDirectory](create-directory.md) вызывает метод `create`, который создает каталог объекта вместе с недостающими родительскими. Методы `getName`, `getPath`, `getPhysicalPath`, `getDirectory`, `getDirectoryName`, `rename`, `getModificationTime`, `getCreationTime`, `getLastAccessTime`, `getPermissions` и `isSystem` работают как в классе `FileSystemEntry`. Методы `isDirectory`, `isFile` и `isLink` у каталога возвращают `true`, `false` и `false`.

## Примеры

**Пример 1.** Код создает каталог с файлом и подкаталогом и выводит список элементов. Метод `getChildren` возвращает объекты `File` и `Directory` в порядке, в котором их отдает файловая система. В конце код удаляет каталог:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = $_SERVER['DOCUMENT_ROOT'] . '/upload/demo_api_dir';

try
{
    $directory = Directory::createDirectory($path);
    $directory->createSubdirectory('units');
    File::putFileContents($path . '/statuses.txt', 'draft');

    $names = [];
    foreach ($directory->getChildren() as $child)
    {
        $names[] = $child->getName() . ($child->isDirectory() ? '/' : '');
    }

    sort($names);
    echo implode(', ', $names);
}
finally
{
    Directory::deleteDirectory($path);
}
```

Код выведет `statuses.txt, units/`.

**Пример 2.** Код очищает каталог — удаляет все файлы и подкаталоги, а сам каталог оставляет. В конце код удаляет каталог:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = $_SERVER['DOCUMENT_ROOT'] . '/upload/demo_api_dir';

try
{
    File::putFileContents($path . '/units/kg.txt', 'kg');
    File::putFileContents($path . '/statuses.txt', 'draft');

    $directory = new Directory($path);
    foreach ($directory->getChildren() as $child)
    {
        $child->delete();
    }

    var_dump($directory->isExists());
    var_dump(count($directory->getChildren()));
}
finally
{
    Directory::deleteDirectory($path);
}
```

Код выведет `bool(true)` и `int(0)`.

## Смотрите также

- [File](../file/index.md)
- [Path](../path/index.md)
