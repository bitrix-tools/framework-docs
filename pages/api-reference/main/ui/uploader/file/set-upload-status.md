---
title: Задать статус загрузки File::setUploadStatus
description: Метод File::setUploadStatus задает статус загрузки файла и записывает его в журнал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setUploadStatus` задает статус загрузки файла и записывает его в журнал. Когда приняты все копии, метод [saveFile](save-file.md) сам вызывает его со значением `uploaded`.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function setUploadStatus($status)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| status\* | `string` | Задает статус. Значение `uploaded` означает, что файл загружен полностью |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод принимает любое значение и не проверяет, есть ли файл на диске.
- Если статус равен `uploaded`, метод [saveFile](save-file.md) не записывает новые части. Не задавайте этот статус вручную, пока файл не загружен.

## Примеры

**Пример.** Код по очереди задает два статуса и после каждого проверяет, загружен ли файл:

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
    $file->setUploadStatus('inprogress');
    var_dump($file->isUploaded());

    $file->setUploadStatus('uploaded');
    var_dump($file->isUploaded());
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

- [File::isUploaded](is-uploaded.md)
- [File::saveFile](save-file.md)
- [File::setExecuteStatus](set-execute-status.md)
