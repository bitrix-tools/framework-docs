---
title: Переименовать FileSystemEntry::rename
description: Метод rename переименовывает или перемещает запись и обновляет путь внутри объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод переименовывает или перемещает запись. После успеха объект хранит новый путь.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function rename($newPath)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| newPath\* | `string` | Задает новый полный путь. Каталог нового пути должен существовать, метод его не создает. Не передавайте пустую строку |

## Возвращаемое значение

Возвращает `bool` — результат переименования. Если переименовать не удалось, метод возвращает `false`, и путь в объекте остается прежним.

Если записи по старому пути нет, метод ничего не переименовывает, возвращает `true` и только меняет путь в объекте.

Пустой новый путь метод не проверяет. Для существующей записи результат зависит от функции PHP `rename`. Для несуществующей записи метод вернет `true`, а [getPath](get-path.md) после этого вернет `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Новый путь содержит нулевой байт или через `..` поднимается выше начала пути |

## Примеры

**Пример.** Код переименовывает файл и выводит новый путь:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
if ($file->rename(Application::getDocumentRoot() . '/upload/demo-units-archive.txt'))
{
    echo $file->getPath();
}
```

Результат — путь в объекте меняется на новый.

**Пример.** Путь, который через `..` поднимается выше начала, вызывает исключение:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\IO\InvalidPathException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');

try
{
    $file->rename('/../../demo-units.txt');
}
catch (InvalidPathException $e)
{
    echo 'Invalid path';
}
```

Результат — `Invalid path`, путь в объекте не меняется.

## Смотрите также

- [FileSystemEntry::getPath](get-path.md)
- [FileSystemEntry::delete](delete.md)
