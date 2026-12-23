---
title: Получить идентификатор файла File::getId
description: Метод File::getId возвращает идентификатор, под которым файл пришел в запросе загрузки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getId` возвращает идентификатор файла из запроса. В ответе загрузчика этот идентификатор служит ключом, по которому браузер находит файл в очереди.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает строку из ключа `id`, который передали в [конструктор](construct.md).

## Особенности

Браузер задает идентификатор сам, и метод возвращает его без проверки. Экранируйте значение перед выводом в HTML функцией `htmlspecialcharsbx` и не подставляйте его в путь. Для имени каталога используйте [getHash](get-hash.md).

## Примеры

**Пример.** Код создает объект файла и выводит идентификатор:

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
    echo $file->getId();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `unit_passport`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::getHash](get-hash.md)
- [File::getName](get-name.md)
