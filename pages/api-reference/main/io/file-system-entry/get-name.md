---
title: Получить имя FileSystemEntry::getName
description: Метод getName возвращает последний сегмент пути — имя файла или каталога без родительского каталога.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает имя записи — последний сегмент нормализованного пути. Для файла это имя с расширением, для каталога — имя каталога.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getName()
```

## Возвращаемое значение

Возвращает `string`. Если в пути нет разделителя, метод возвращает путь целиком.

Метод работает с нормализованным путем. Завершающие разделители конструктор уже отбросил.

## Примеры

**Пример.** Код выводит имя файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->getName(); // demo-units.txt
```

Результат — `demo-units.txt`.

## Смотрите также

- [FileSystemEntry::getDirectoryName](get-directory-name.md)
- [FileSystemEntry::getPath](get-path.md)
