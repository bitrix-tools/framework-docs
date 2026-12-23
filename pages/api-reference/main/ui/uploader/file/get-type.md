---
title: Получить заявленный тип файла File::getType
description: Метод File::getType возвращает MIME-тип файла, который указал браузер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getType` возвращает MIME-тип файла, который браузер указал в запросе.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getType()
```

## Возвращаемое значение

Метод возвращает строку из ключа `type`, который передали в [конструктор](construct.md).

## Особенности

Метод не читает содержимое файла. Не принимайте решения о безопасности по этому значению. Тип загруженного файла определяйте по файлу на диске, например методом [IO\File::getContentType](../../../io/file/get-content-type.md).

## Примеры

**Пример.** Код создает объект файла и выводит заявленный тип:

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
    echo $file->getType();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `text/plain`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::getName](get-name.md)
- [File::checkFile](check-file.md)
