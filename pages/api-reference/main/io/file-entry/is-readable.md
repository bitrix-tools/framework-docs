---
title: Проверить право на чтение FileEntry::isReadable
description: Абстрактный метод isReadable проверяет, можно ли прочитать файл; реализация File использует is_readable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, можно ли прочитать файл. В базовом классе метод абстрактный, реализация в ядре одна — `File::isReadable`.

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
abstract public function isReadable();
```

## Возвращаемое значение

`File::isReadable` возвращает `bool` — результат функции `is_readable` для физического пути.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Файла по пути нет |

## Примеры

**Пример.** Код проверяет право на чтение файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isReadable());
```

Результат — `bool(true)`, если файл доступен для чтения.

## Смотрите также

- [FileEntry::isWritable](is-writable.md)
- [FileEntry::getContents](get-contents.md)
