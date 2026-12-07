---
title: Получить расширение FileEntry::getExtension
description: Метод getExtension возвращает часть имени файла после последней точки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает расширение файла — часть имени после последней точки. Если точки в имени нет, метод возвращает пустую строку.

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
public function getExtension()
```

## Возвращаемое значение

Возвращает `string`. Для имени `.htaccess` метод вернет `htaccess`. Точка стоит в начале имени, но она последняя.

## Примеры

**Пример.** Код выводит расширение файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->getExtension(); // txt
```

Результат — `txt`.

## Смотрите также

- [FileEntry::getSize](get-size.md)
- [FileSystemEntry::getName](../file-system-entry/get-name.md)
