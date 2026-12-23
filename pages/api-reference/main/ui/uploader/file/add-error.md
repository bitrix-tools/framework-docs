---
title: Добавить ошибку File::addError
description: Метод File::addError добавляет ошибку в коллекцию ошибок файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::addError` добавляет ошибку к файлу. Класс `Package` вызывает его, если файл не прошел проверку или не сохранился, и возвращает браузеру статус `error` для этого файла. После этого класс продолжает обрабатывать остальные файлы пакета.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function addError(Error $error)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| error\* | [Error](../../../error/index.md) | Задает ошибку с текстом и кодом |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Ошибки есть только в самом объекте. Метод не записывает их в журнал, поэтому следующий запрос их не получит.

## Примеры

**Пример.** Код добавляет ошибку и выводит ее код:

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

    echo $file->getErrorCollection()[0]->getCode();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `UNIT_FILE_BROKEN`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::hasError](has-error.md)
- [File::getErrorCollection](get-error-collection.md)
- [File::getErrorMessage](get-error-message.md)
