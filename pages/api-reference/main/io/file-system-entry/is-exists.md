---
title: Проверить существование FileSystemEntry::isExists
description: Абстрактный метод isExists проверяет, есть ли запись по пути; что считать записью, решает реализация.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, существует ли запись по пути. В базовом классе метод абстрактный. Что считать записью, решает наследник.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
abstract public function isExists();
```

## Возвращаемое значение

Возвращает `bool`.

| Реализация | Когда возвращает `true` |
| --- | --- |
| `File::isExists` | По пути есть файл или рабочая символическая ссылка, в том числе на каталог. Для каталога и битой ссылки возвращает `false` |
| `Directory::isExists` | По пути есть каталог. Для файла возвращает `false` |

Реализации запоминают результат. Объект проверяет диск заново после вызова своих методов `delete`, `rename`, `putContents` или `create`. Если запись изменили в обход объекта, повторный вызов вернет прежнее значение. Создайте новый объект, чтобы проверить диск заново.

## Примеры

**Пример.** Код проверяет, есть ли файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->isExists());
```

Результат — `true`, если запись есть, иначе `false`.

## Смотрите также

- [FileSystemEntry::isFile](is-file.md)
- [FileSystemEntry::isDirectory](is-directory.md)
