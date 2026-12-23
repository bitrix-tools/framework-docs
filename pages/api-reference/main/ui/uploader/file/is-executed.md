---
title: Проверить, обработан ли файл File::isExecuted
description: Метод File::isExecuted проверяет, вызвал ли загрузчик обработчики загруженного файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::isExecuted` проверяет, вызвал ли загрузчик обработчики события `onFileIsUploaded` для этого файла.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function isExecuted()
```

## Возвращаемое значение

Метод возвращает `true`, если статус обработки равен `executed`, иначе — `false`.

## Особенности

Результат не показывает, успешно ли прошла обработка. Чтобы узнать об ошибках, вызовите [hasError](has-error.md).

## Примеры

**Пример.** Код проверяет новый файл, а затем файл со статусом `executed`:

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
    var_dump($file->isExecuted());

    $file->setExecuteStatus('executed');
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
bool(false)
bool(true)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::setExecuteStatus](set-execute-status.md)
- [File::isUploaded](is-uploaded.md)
