---
title: Задать статус обработки File::setExecuteStatus
description: Метод File::setExecuteStatus задает статус обработки файла и записывает его в журнал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setExecuteStatus` задает статус обработки файла и записывает его в журнал. Перед событием `onFileIsUploaded` класс `Package` задает статус `executed`, чтобы обработчики не сработали для файла второй раз.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function setExecuteStatus($status)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| status\* | `string` | Задает статус. Значение `executed` означает, что загрузчик уже вызвал обработчики `onFileIsUploaded` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод принимает любое значение и сам не вызывает обработчики.
- Класс `Package` задает статус до вызова обработчиков. Поэтому статус `executed` не означает, что обработчики сработали без ошибок.
- Если браузер восстанавливает файл в поле, `Package` сбрасывает статус значением `none`.

## Примеры

**Пример.** Код отмечает файл как обработанный, а затем сбрасывает статус:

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
    $file->setExecuteStatus('executed');
    var_dump($file->isExecuted());

    $file->setExecuteStatus('none');
    var_dump($file->isExecuted());
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
bool(true)
bool(false)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::isExecuted](is-executed.md)
- [File::setUploadStatus](set-upload-status.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
