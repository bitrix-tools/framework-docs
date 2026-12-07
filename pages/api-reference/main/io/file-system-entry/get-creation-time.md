---
title: Получить время создания FileSystemEntry::getCreationTime
description: Метод getCreationTime возвращает результат filectime для физического пути записи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает результат функции PHP `filectime` для записи. На Unix функция возвращает время изменения метаданных записи, на Windows — время создания. Если записи нет, метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getCreationTime()
```

## Возвращаемое значение

Возвращает `int` — время в формате Unix timestamp. Если функция `filectime` не смогла получить время, метод возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Записи нужного типа по пути нет. Для `File` нужен файл, для `Directory` — каталог |

## Примеры

**Пример.** Код выводит время `filectime` файла в виде даты:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo date('Y-m-d H:i:s', $file->getCreationTime());
```

Результат — дата и время изменения inode, например `2026-12-07 11:04:14`.

## Смотрите также

- [FileSystemEntry::getModificationTime](get-modification-time.md)
- [FileSystemEntry::getLastAccessTime](get-last-access-time.md)
