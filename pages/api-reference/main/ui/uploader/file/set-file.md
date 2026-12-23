---
title: Записать данные копии File::setFile
description: Метод File::setFile записывает данные копии файла в объект и в журнал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setFile` записывает данные одной копии в объект и сохраняет их в журнал. Метод [saveFile](save-file.md) вызывает его после каждой принятой части.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function setFile($code, $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает код копии, например `default` |
| data\* | `array` | Задает данные копии. Ключи описаны на странице [getFile](get-file.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет данные копии целиком. Чтобы изменить один ключ, прочитайте массив методом [getFile](get-file.md), измените его и передайте обратно.
- Метод не проверяет данные и не переносит файл на диске. Не передавайте в `tmp_name` путь из запроса, иначе загрузчик будет работать с посторонним файлом. Чтобы принять файл, вызовите метод [saveFile](save-file.md).
- Запись данных не меняет статус файла. После записи последней копии метод [saveFile](save-file.md) задает статус методом [setUploadStatus](set-upload-status.md).

## Примеры

**Пример.** Код записывает данные копии и добавляет к ним еще один ключ:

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
    $file->setFile('preview', ['name' => 'passport.txt', 'size' => 4]);

    $preview = $file->getFile('preview');
    $preview['comment'] = 'First page';
    $file->setFile('preview', $preview);

    echo implode(', ', array_keys($file->getFile('preview')));
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `name, size, comment`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::getFile](get-file.md)
- [File::saveFile](save-file.md)
- [File::saveLog](save-log.md)
