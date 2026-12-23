---
title: Проверить, загружен ли файл File::isUploaded
description: Метод File::isUploaded проверяет, получил ли файл статус uploaded.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::isUploaded` проверяет, загружен ли файл полностью вместе со всеми копиями.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function isUploaded()
```

## Возвращаемое значение

Метод возвращает `true`, если статус загрузки равен `uploaded`, иначе — `false`.

## Особенности

Метод проверяет только статус в данных объекта, а не файл на диске. Временный каталог могли очистить, поэтому перед чтением проверьте файл функцией `file_exists`.

## Примеры

**Пример.** Код проверяет новый файл, а затем файл со статусом `uploaded`:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Uploader\File;
use Bitrix\Main\UI\Uploader\Package;

// Запрос загрузчика с одним файлом
$_SERVER['REQUEST_METHOD'] = 'POST';
$_POST['bxu_info'] = ['filesCount' => 1];

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = \CTempFile::GetDirectoryName(1);
$package = new Package($path, 'unit_documents', 'pIndex1');
$file = new File($package, [
    'id' => 'unit_passport',
    'name' => 'passport.txt',
    'type' => 'text/plain',
    'size' => 10,
]);

try
{
    var_dump($file->isUploaded());

    $file->setUploadStatus('uploaded');
    var_dump($file->isUploaded());
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
bool(false)
bool(true)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::setUploadStatus](set-upload-status.md)
- [File::isExecuted](is-executed.md)
