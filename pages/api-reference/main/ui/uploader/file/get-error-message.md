---
title: Получить текст ошибок File::getErrorMessage
description: Метод File::getErrorMessage возвращает тексты всех ошибок файла одной строкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getErrorMessage` соединяет тексты всех ошибок файла в одну строку. Класс `Package` возвращает эту строку браузеру в ключе `error`.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getErrorMessage()
```

## Возвращаемое значение

Метод возвращает строку, а если ошибок нет — пустую строку. Если у ошибки нет текста, метод берет ее код.

## Особенности

- Метод соединяет тексты без пробела и других разделителей. Чтобы вывести ошибки отдельно, обойдите коллекцию из [getErrorCollection](get-error-collection.md).
- Метод не экранирует текст. Перед выводом в HTML передайте его в функцию `htmlspecialcharsbx`.

## Примеры

**Пример.** Код добавляет ошибку с текстом и ошибку только с кодом:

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
    $file->addError(new Error('Файл поврежден.', 'UNIT_FILE_BROKEN'));
    $file->addError(new Error('', 'UNIT_FILE_UNSIGNED'));

    echo $file->getErrorMessage();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `Файл поврежден.UNIT_FILE_UNSIGNED`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::getErrorCollection](get-error-collection.md)
- [File::hasError](has-error.md)
