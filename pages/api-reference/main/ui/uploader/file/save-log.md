---
title: Сохранить данные в журнал File::saveLog
description: Метод File::saveLog записывает данные файла в журнал, из которого их прочитает следующий запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::saveLog` записывает данные объекта в файл `.log` в каталоге файла. Следующий запрос восстанавливает из него состояние загрузки.

Методы [setFile](set-file.md), [setUploadStatus](set-upload-status.md), [setExecuteStatus](set-execute-status.md) и [fromArray](from-array.md) вызывают `saveLog` сами. Отдельный вызов нужен сразу после [конструктора](construct.md), который журнал не записывает.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function saveLog()
```

## Возвращаемое значение

Метод ничего не возвращает. Он не сообщает об ошибке записи.

## Особенности

- Если каталога файла еще нет, метод создает его.
- Метод не записывает в журнал объекты. Они остаются только в памяти, и следующий запрос их не получит.
- Если данные не изменились с последней записи, метод не записывает журнал. Сведения о последней записи общие для всех объектов класса в одном запросе. Поэтому после [deleteCache](delete-cache.md) повторный вызов с прежними данными не создаст журнал заново.
- Метод сравнивает данные нестрого. Например, замена `null` на пустую строку не попадет в журнал.

## Примеры

**Пример.** Код записывает журнал и проверяет, что файл журнала появился:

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
    $logPath = $path . $file->getHash() . '/.log';
    var_dump(file_exists($logPath));

    $file->saveLog();
    var_dump(file_exists($logPath));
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

- [File::__construct](construct.md)
- [File::deleteCache](delete-cache.md)
- [File::fromArray](from-array.md)
