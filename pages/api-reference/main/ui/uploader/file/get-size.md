---
title: Получить заявленный размер файла File::getSize
description: Метод File::getSize возвращает размер файла в байтах, который указал браузер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getSize` возвращает размер всего файла, который браузер указал в запросе. Пока файл приходит частями, это единственные сведения о полном размере.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getSize()
```

## Возвращаемое значение

Метод возвращает размер в байтах из ключа `size`, который передали в [конструктор](construct.md). Из запроса значение приходит строкой, поэтому приводите его к целому числу.

## Особенности

Метод не измеряет файл на диске. Когда загрузка закончится, проверьте фактический размер функцией `filesize` по пути из ключа `tmp_name` копии. Как это сделать — на странице [checkFile](check-file.md#after-upload).

## Примеры

**Пример.** Код создает объект файла и выводит заявленный размер:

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
    echo (int)$file->getSize();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `10`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::checkFile](check-file.md)
- [File::getType](get-type.md)
