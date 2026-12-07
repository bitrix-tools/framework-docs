---
title: Создать подкаталог DirectoryEntry::createSubdirectory
description: Абстрактный метод createSubdirectory создает подкаталог и возвращает объект каталога; реализация Directory создает его рекурсивно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод создает подкаталог в текущем каталоге. В базовом классе метод абстрактный, реализация в ядре одна — `Directory::createSubdirectory`.

Сигнатура метода в классе `Bitrix\Main\IO\DirectoryEntry`:

```php
abstract public function createSubdirectory($name);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя подкаталога относительно текущего каталога. Имя может содержать вложенные сегменты через `/`, например `a/b`. Метод создаст все недостающие каталоги. Сегменты `..` метод разворачивает, поэтому имя `../demo` создаст каталог рядом с текущим. Проверяйте имя, если оно приходит из запроса |

## Возвращаемое значение

`Directory::createSubdirectory` возвращает объект `Bitrix\Main\IO\Directory` для подкаталога. Если подкаталог уже существует, метод возвращает объект и ничего не создает. Пустое имя дает объект с путем текущего каталога.

Новый каталог получает права из константы `BX_DIR_PERMISSIONS`.

При настройках по умолчанию неудачное создание каталога исключения не вызывает. Метод возвращает объект несуществующего каталога. Проверьте результат методом [isExists](../file-system-entry/is-exists.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Имя содержит нулевой байт или через `..` поднимается выше начала пути |
| `\ErrorException` | Создать каталог не удалось, и настройка `exception_handling` в файле `.settings.php` превращает предупреждения PHP `E_WARNING` в исключения |

## Примеры

**Пример.** Код создает подкаталог `demo-units` в каталоге загрузок, проверяет, что он появился, и выводит его путь:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dir = new Directory(Application::getDocumentRoot() . '/upload');
$subdir = $dir->createSubdirectory('demo-units');
if ($subdir->isExists())
{
    echo $subdir->getPath();
}
```

Результат — путь подкаталога, например `/home/bitrix/www/upload/demo-units`.

## Смотрите также

- [DirectoryEntry::create](create.md)
- [DirectoryEntry::getChildren](get-children.md)
