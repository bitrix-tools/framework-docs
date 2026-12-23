---
title: Проверить, есть ли ошибки File::hasError
description: Метод File::hasError проверяет, есть ли у файла ошибки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::hasError` проверяет, есть ли у файла ошибки. Вызывайте метод после создания объекта, потому что обработчик события в [конструкторе](construct.md) может отклонить файл.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function hasError()
```

## Возвращаемое значение

Метод возвращает `true`, если в коллекции есть хотя бы одна ошибка, иначе — `false`.

## Особенности

Методы [checkFile](check-file.md) и [saveFile](save-file.md) возвращают ошибки в объекте `Result` и не добавляют их к файлу. Чтобы `hasError` учел такую ошибку, передайте ее в [addError](add-error.md).

## Примеры

**Пример.** Код проверяет файл до и после добавления ошибки:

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
    var_dump($file->hasError());

    $file->addError(new Error('Файл поврежден', 'UNIT_FILE_BROKEN'));
    var_dump($file->hasError());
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

- [File::addError](add-error.md)
- [File::getErrorMessage](get-error-message.md)
