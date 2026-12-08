---
title: Удалить каталог Directory::deleteDirectory
description: Метод Directory::deleteDirectory удаляет каталог по пути вместе со всеми файлами и подкаталогами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Directory::deleteDirectory` удаляет каталог по пути вместе со всеми файлами и подкаталогами. Метод создает объект `Directory` и вызывает его метод `delete`. Аналог в классическом API — функция `DeleteDirFilesEx`.

Сигнатура метода в классе `Bitrix\Main\IO\Directory`:

```php
public static function deleteDirectory($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает полный путь к каталогу |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Если каталога нет, метод ничего не делает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Путь пустой, не строка, содержит нулевой байт или `..` поднимается выше начала пути |
| `Bitrix\Main\IO\FileDeleteException` | Не удалось удалить файл или каталог |

## Особенности

- Если по пути лежит файл или символическая ссылка, метод удаляет их. Для ссылки на каталог метод удаляет только ссылку.
- Метод удаляет содержимое по одному элементу. Если на каком-то элементе возникает `FileDeleteException`, метод не восстанавливает уже удаленные элементы.
- Чтобы очистить каталог и оставить его на месте, удалите элементы из `getChildren` по одному. Пример — на странице класса [Directory](index.md).
- Функция `DeleteDirFilesEx($path, $root = null)` из классического API принимает путь относительно `$root`, по умолчанию — от корня сайта. Функция не удаляет пути `''` и `'/'`, при ошибке возвращает `false` и продолжает удалять остальные элементы. Для пути, которого нет, она тоже возвращает `false`.

## Примеры

**Пример.** Код создает каталог с файлом и подкаталогом, удаляет его и проверяет, что каталога нет:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = $_SERVER['DOCUMENT_ROOT'] . '/upload/demo_api_dir';

try
{
    File::putFileContents($path . '/units/kg.txt', 'kg');

    Directory::deleteDirectory($path);

    var_dump(Directory::isDirectoryExists($path));
}
finally
{
    Directory::deleteDirectory($path);
}
```

Код выведет `bool(false)`.

## Смотрите также

- [Directory::createDirectory](create-directory.md)
- [File::deleteFile](../file/delete-file.md)
