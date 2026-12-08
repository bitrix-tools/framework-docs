---
title: Создать каталог Directory::createDirectory
description: Метод Directory::createDirectory создает каталог по пути вместе с недостающими родительскими каталогами и возвращает объект Directory.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Directory::createDirectory` создает каталог по пути вместе с недостающими родительскими каталогами. Метод создает объект `Directory` и вызывает его метод `create`. Аналог в классическом API — функция `CheckDirPath`.

Сигнатура метода в классе `Bitrix\Main\IO\Directory`:

```php
public static function createDirectory($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает полный путь к каталогу |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\IO\Directory` для каталога по пути. Если каталог уже есть, метод ничего не создает и возвращает объект.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Путь пустой, не строка, содержит нулевой байт или `..` поднимается выше начала пути |
| `\ErrorException` | Функция `mkdir` не создала каталог, а в параметре `exception_errors_types` файла `.settings.php` включен `E_WARNING` |

## Особенности

- Метод создает каждый недостающий каталог с правами из константы `BX_DIR_PERMISSIONS`.
- При стандартных настройках обработки ошибок метод не сообщает, удалось ли создать каталог. Например, если на месте родительского каталога лежит файл, метод возвращает объект, а каталога нет. Проверьте результат методом `isExists` объекта.
- Функция `CheckDirPath` из классического API отбрасывает последнюю часть пути как имя файла, если путь не заканчивается на `/`, и возвращает `true` или `false`. Метод `createDirectory` создает каталог по всему пути и возвращает объект.

## Примеры

**Пример.** Код создает каталог `units` внутри `demo_api_dir`, проверяет его и удаляет `demo_api_dir`:

```php
<?php
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = $_SERVER['DOCUMENT_ROOT'] . '/upload/demo_api_dir';

try
{
    $directory = Directory::createDirectory($path . '/units');

    var_dump($directory->isExists());
    var_dump(Directory::isDirectoryExists($path));
}
finally
{
    Directory::deleteDirectory($path);
}
```

Код выведет `bool(true)` и `bool(true)`. Метод создал и `units`, и родительский каталог `demo_api_dir`.

## Смотрите также

- [Directory::deleteDirectory](delete-directory.md)
- [Directory::isDirectoryExists](is-directory-exists.md)
