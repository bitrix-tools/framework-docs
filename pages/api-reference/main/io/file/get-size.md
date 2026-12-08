---
title: Получить размер файла File::getSize
description: Метод File::getSize возвращает размер файла в байтах. После записи в том же запросе размер может быть устаревшим из-за кеша stat в PHP.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getSize` возвращает размер файла в байтах. Базовый класс `Bitrix\Main\IO\FileEntry` объявляет метод абстрактным, а класс `File` реализует его.

Сигнатура метода в классе `Bitrix\Main\IO\File`:

```php
public function getSize()
```

## Возвращаемое значение

Метод возвращает размер файла в байтах. Размер метод получает функцией PHP `filesize`.

Если PHP работает в 32-битном режиме и в `.settings.php` параметр `large_files_32bit_support` равен `true`, метод считает размер перемещением указателя через `fseek` и возвращает число типа `float`. Так метод определяет размер файлов больше 2 Гб.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Файла нет |
| `Bitrix\Main\IO\FileOpenException` | Не удалось открыть файл в 32-битном режиме с параметром `large_files_32bit_support` |

## Особенности

{% note warning "" %}

Метод не сбрасывает кеш `stat` в PHP. Если код изменил файл в том же запросе, например через указатель из [open](open.md) или функцией `file_put_contents`, метод может вернуть старый размер. Перед вызовом сбросьте кеш для файла функцией `clearstatcache(true, $file->getPhysicalPath())`.

{% endnote %}

Метод `putContents` кеш `stat` тоже не сбрасывает. Если до записи размер этого файла в запросе не читали, метод вернет новый размер, как в первом примере ниже. Если размер уже читали, после записи тоже вызывайте `clearstatcache`.

## Примеры

**Пример.** Код записывает строку в файл и выводит размер. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-api-units.txt');

try
{
    $file->putContents("kg\nm\nl\n");
    echo $file->getSize();
}
finally
{
    $file->delete();
}
```

Код выведет `7`.

**Пример.** Код дописывает данные через указатель файла и получает размер до и после сброса кеша `stat`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\IO\FileStreamOpenMode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-api-units.txt');

try
{
    $file->putContents('kg');
    echo $file->getSize() . ' ';

    $pointer = $file->open(FileStreamOpenMode::APPEND);
    fwrite($pointer, ';m;l');
    $file->close();
    echo $file->getSize() . ' ';

    clearstatcache(true, $file->getPhysicalPath());
    echo $file->getSize();
}
finally
{
    $file->delete();
}
```

Код выведет `2 2 6`. Второй вызов вернул размер из кеша `stat`.

## Смотрите также

- [File::putFileContents](put-file-contents.md)
- [File::open](open.md)
