---
title: Получить объект каталога FileSystemEntry::getDirectory
description: Метод getDirectory создает объект Directory для каталога, в котором лежит запись.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает новый объект `Directory` для каталога, в котором лежит запись. Путь каталога метод берет из [getDirectoryName](get-directory-name.md). Идентификатор сайта исходного объекта новый объект не получает.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getDirectory()
```

## Возвращаемое значение

Возвращает `Bitrix\Main\IO\Directory`. Объект создается при каждом вызове, кеша нет.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Запись лежит в корне. Путь каталога пустой |

## Примеры

**Пример.** Код выводит путь каталога, в котором лежит файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->getDirectory()->getPath(); // <корень сайта>/upload
```

Результат — `<корень сайта>/upload`.

## Смотрите также

- [FileSystemEntry::getDirectoryName](get-directory-name.md)
- [File](../file/index.md)
