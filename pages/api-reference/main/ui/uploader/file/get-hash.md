---
title: Получить хеш файла File::getHash
description: Метод File::getHash возвращает хеш файла, по которому загрузчик ищет его во временном каталоге.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getHash` возвращает хеш файла. Обработчики событий загрузки получают этот хеш, а методы [deleteFile](delete-file.md) и [viewFile](view-file.md) принимают его как аргумент.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getHash()
```

## Возвращаемое значение

Метод возвращает строку, которую вычислил метод [initHash](init-hash.md) при создании объекта.

## Особенности

Метод [fromArray](from-array.md) не меняет хеш, даже если передать в массиве другое значение.

## Примеры

**Пример.** Код создает объект файла и сравнивает его хеш с результатом `initHash`:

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
    var_dump($file->getHash() === File::initHash(['id' => 'unit_passport']));
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `bool(true)`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::initHash](init-hash.md)
- [File::deleteFile](delete-file.md)
- [File::viewFile](view-file.md)
