---
title: Проверить, существует ли каталог Directory::isDirectoryExists
description: Метод Directory::isDirectoryExists проверяет, есть ли по пути каталог, и возвращает false для файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Directory::isDirectoryExists` проверяет, есть ли каталог по пути. Метод создает объект `Directory` и вызывает его метод `isExists`.

Сигнатура метода в классе `Bitrix\Main\IO\Directory`:

```php
public static function isDirectoryExists($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает полный путь к каталогу |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если по пути есть каталог или символическая ссылка на каталог. Для файла и для пути, которого нет, метод возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Путь пустой, не строка, содержит нулевой байт или `..` поднимается выше начала пути |

## Примеры

**Пример.** Код проверяет каталог `/bitrix` и файл `.settings.php`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$documentRoot = Application::getDocumentRoot();

var_dump(Directory::isDirectoryExists($documentRoot . '/bitrix'));
var_dump(Directory::isDirectoryExists($documentRoot . '/bitrix/.settings.php'));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Directory::createDirectory](create-directory.md)
- [File::isFileExists](../file/is-file-exists.md)
