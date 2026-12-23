---
title: Получить имя файла File::getName
description: Метод File::getName возвращает имя файла, которое указал браузер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getName` возвращает имя файла из запроса. Метод [checkFile](check-file.md) проверяет расширение по этому имени, а метод [saveFile](save-file.md) записывает имя в данные каждой копии.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getName()
```

## Возвращаемое значение

Метод возвращает строку из ключа `name`, который передали в [конструктор](construct.md).

## Особенности

- Имя задает браузер, и метод возвращает его без проверки. Не составляйте из имени путь на диске. Перед выводом в HTML экранируйте имя функцией `htmlspecialcharsbx`.
- Во временном каталоге файл лежит под кодом копии, например `default`, а не под своим именем.
- Чтобы сохранить файл, передайте данные копии в `CFile::SaveFile`. Этот метод сам проверит имя и подберет безопасное имя на диске.

## Примеры

**Пример.** Код создает объект файла и выводит имя:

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
    echo $file->getName();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `passport.txt`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::getType](get-type.md)
- [File::getSize](get-size.md)
- [File::checkFile](check-file.md)
