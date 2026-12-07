---
title: Проверить, ссылка ли это FileSystemEntry::isLink
description: Абстрактный метод isLink сообщает, является ли запись символической ссылкой; в ядре обе реализации возвращают false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сообщает, является ли запись символической ссылкой. В базовом классе метод абстрактный.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
abstract public function isLink();
```

## Возвращаемое значение

Возвращает `bool`. Обе реализации в ядре возвращают `false`, даже если по пути лежит символическая ссылка. Чтобы проверить ссылку, передайте результат [getPhysicalPath](get-physical-path.md) в функцию PHP `is_link`.

| Реализация | Значение |
| --- | --- |
| `FileEntry::isLink`, наследует `File` | `false` |
| `DirectoryEntry::isLink`, наследует `Directory` | `false` |

## Примеры

**Пример.** Код проверяет объект файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isLink()); // false
```

Результат — `false`.

## Смотрите также

- [FileSystemEntry::isExists](is-exists.md)
- [FileSystemEntry::isFile](is-file.md)
