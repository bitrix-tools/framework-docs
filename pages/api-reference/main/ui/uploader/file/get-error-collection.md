---
title: Получить коллекцию ошибок File::getErrorCollection
description: Метод File::getErrorCollection возвращает коллекцию ошибок файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getErrorCollection` возвращает коллекцию ошибок файла. Используйте его, если нужны коды ошибок. Чтобы получить общий текст, вызовите метод [getErrorMessage](get-error-message.md).

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getErrorCollection()
```

## Возвращаемое значение

Метод возвращает объект [ErrorCollection](../../../error-collection/index.md). Если ошибок нет, коллекция пустая.

## Особенности

Метод возвращает сам объект, а не копию. Если изменить коллекцию, изменятся и ошибки файла.

## Примеры

**Пример.** Код добавляет две ошибки и выводит их коды:

```php
<?php
use Bitrix\Main\Error;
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
    $file->addError(new Error('Файл поврежден', 'UNIT_FILE_BROKEN'));
    $file->addError(new Error('Нет подписи', 'UNIT_FILE_UNSIGNED'));

    foreach ($file->getErrorCollection() as $error)
    {
        echo $error->getCode(), PHP_EOL;
    }
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
UNIT_FILE_BROKEN
UNIT_FILE_UNSIGNED
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::addError](add-error.md)
- [File::getErrorMessage](get-error-message.md)
- [ErrorCollection](../../../error-collection/index.md)
