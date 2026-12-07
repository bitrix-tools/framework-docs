---
title: Получить права доступа FileSystemEntry::getPermissions
description: Метод getPermissions возвращает результат fileperms для физического пути записи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает результат функции PHP `fileperms` для записи — тип и права доступа. Если записи нет, метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getPermissions()
```

## Возвращаемое значение

Возвращает `int` — тип и права доступа в числовом виде. Если функция `fileperms` не смогла получить права, метод возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Записи нужного типа по пути нет. Для `File` нужен файл, для `Directory` — каталог |

## Примеры

**Пример.** Код выводит права файла в восьмеричном виде:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
printf('%o', $file->getPermissions());
```

Результат — например `100644`.

## Смотрите также

- [FileSystemEntry::markWritable](mark-writable.md)
