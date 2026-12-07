---
title: Получить имя каталога FileSystemEntry::getDirectoryName
description: Метод getDirectoryName возвращает путь каталога, в котором лежит запись, без последнего сегмента пути.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает путь каталога без имени записи. Для пути `/upload/demo-units.txt` результат — `/upload`.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getDirectoryName()
```

## Возвращаемое значение

Возвращает `string` — часть нормализованного пути до последнего разделителя.

Если запись лежит в корне, метод возвращает пустую строку. Объект каталога с пустым путем создать нельзя. Конструктор выбрасывает `Bitrix\Main\IO\InvalidPathException`.

## Примеры

**Пример.** Код выводит путь каталога файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->getDirectoryName(); // <корень сайта>/upload
```

Результат — `<корень сайта>/upload`.

## Смотрите также

- [FileSystemEntry::getName](get-name.md)
- [FileSystemEntry::getDirectory](get-directory.md)
