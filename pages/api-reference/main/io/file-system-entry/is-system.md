---
title: Проверить, служебный ли путь FileSystemEntry::isSystem
description: Метод isSystem сообщает, ведет ли путь в служебный каталог Битрикса — bitrix, каталог загрузок, local или urlrewrite.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает `true`, если путь скрытый или ведет в служебный каталог сайта. Скрытым считается путь, в котором есть сочетание `/.`.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function isSystem()
```

## Возвращаемое значение

Возвращает `bool`. Значение `true` означает, что путь скрытый или служебный.

| Условие | Пример пути | Результат |
| --- | --- | --- |
| В пути есть `/.` в любом месте, в том числе вне корня сайта | `<корень сайта>/demo/.hidden` | `true` |
| Первый каталог после корня сайта — `bitrix` | `<корень сайта>/bitrix/modules` | `true` |
| Первый каталог — каталог загрузок | `<корень сайта>/upload/file.txt` | `true` |
| Первый каталог — `local` | `<корень сайта>/local/php_interface` | `true` |
| Первый сегмент — `urlrewrite.php` | `<корень сайта>/urlrewrite.php` | `true` |
| Любой другой первый каталог | `<корень сайта>/bitrix2/file.txt` | `false` |
| Путь вне корня сайта без `/.` | `/tmp/file.txt` | `false` |

Имя каталога загрузок метод берет из параметра `upload_dir` модуля `main`. Значение по умолчанию — `upload`. Метод приводит первый сегмент пути к нижнему регистру и отбрасывает завершающие точки. Значение `upload_dir` метод сравнивает как есть. Если в `upload_dir` есть заглавные буквы, каталог загрузок служебным не считается.

Корень сайта метод получает через `Application::getDocumentRoot()`. Если объект создан с идентификатором сайта, корень берется у этого сайта.

Метод сравнивает только первый каталог после корня сайта. Путь `<корень сайта>/bitrix2` служебным не считается, а вложенный `<корень сайта>/bitrix/local` считается.

## Примеры

**Пример.** Код проверяет файл ядра, файл в каталоге загрузок и файл в корне сайта:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/bitrix/modules/main/include.php');
var_dump($file->isSystem()); // true

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isSystem()); // true

$file = new File(Application::getDocumentRoot() . '/demo-units.txt');
var_dump($file->isSystem()); // false
```

Результат — `true`, `true`, `false`.

## Смотрите также

- [FileSystemEntry::getPath](get-path.md)
- [FileSystemEntry::getPhysicalPath](get-physical-path.md)
