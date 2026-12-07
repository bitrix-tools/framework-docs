---
title: Создать каталог DirectoryEntry::create
description: Метод create создает каталог и недостающие родительские каталоги; если каталог уже есть, метод ничего не делает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод создает каталог и недостающие родительские каталоги методом [createSubdirectory](create-subdirectory.md). Если каталог уже существует, метод ничего не делает.

Сигнатура метода в классе `Bitrix\Main\IO\DirectoryEntry`:

```php
public function create()
```

## Возвращаемое значение

Метод ничего не возвращает и не сообщает, создал ли каталог. Чтобы убедиться, что каталог есть, вызовите после `create` метод [isExists](../file-system-entry/is-exists.md). Метод `isExists` проверит диск заново.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Не существует каталог первого уровня пути, например `/missing` в пути `/missing/a/b` |
| `\ErrorException` | Создать каталог не удалось, и настройка `exception_handling` в файле `.settings.php` превращает предупреждения PHP `E_WARNING` в исключения |

При настройках по умолчанию неудачное создание каталога исключения не вызывает. Метод завершается без ошибки, а `isExists` возвращает `false`.

## Примеры

**Пример.** Код создает каталог `inner` и недостающий каталог `demo-units`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dir = new Directory(Application::getDocumentRoot() . '/upload/demo-units/inner');
$dir->create();
```

Результат — каталог и недостающие родительские каталоги созданы.

**Пример.** Если не существует каталог первого уровня пути, метод выбрасывает исключение:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\IO\InvalidPathException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    $dir = new Directory('/demo-missing-dir');
    $dir->create();
}
catch (InvalidPathException $e)
{
    echo 'Invalid path';
}
```

Результат — `Invalid path`.

## Смотрите также

- [DirectoryEntry::createSubdirectory](create-subdirectory.md)
- [FileSystemEntry::isExists](../file-system-entry/is-exists.md)
