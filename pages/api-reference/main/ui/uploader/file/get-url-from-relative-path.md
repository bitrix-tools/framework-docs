---
title: Получить адрес просмотра файла File::getUrlFromRelativePath
description: Метод File::getUrlFromRelativePath возвращает адрес просмотра временного файла по пути внутри временного каталога.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getUrlFromRelativePath` возвращает адрес, по которому пользователь может посмотреть загруженный временный файл в браузере. Метод `Uploader::getPaths` вызывает его, чтобы построить пару из пути и адреса.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function getUrlFromRelativePath($tmpName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tmpName\* | `string` | Задает путь к копии файла относительно корня временных файлов. Начните путь с косой черты. Метод `CTempFile::GetAbsoluteRoot` возвращает корень |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку с адресом из ключа `~url` копии. Если файла нет или в журнале рядом с ним нет такой копии, метод возвращает `false`.

## Особенности

- Адрес ведет на служебную страницу `/bitrix/tools/upload.php`. Чтобы задать другую страницу, укажите ее в параметре `entryPointUrl` в настройках `main.fileinput`.
- Служебная страница ищет файл в каталоге загрузчика со значениями `controlId` и `moduleId` по умолчанию. Если код создал загрузчик с другими значениями, страница не найдет файл.
- Метод не проверяет права и привязку файла к сессии. Когда пользователь открывает адрес, метод [viewFile](view-file.md) проверяет только привязку. Он тоже не проверяет права на объект.
- Не передавайте в метод путь из запроса без проверки. Берите путь из данных копии, которые вернул [getFile](get-file.md).

## Примеры

**Пример.** Код загружает файл из одной части, получает адрес просмотра и выводит путь из этого адреса:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Uploader\File;
use Bitrix\Main\UI\Uploader\Package;
use Bitrix\Main\UI\Uploader\Storage;
use Bitrix\Main\Web\Uri;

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
    $partPath = $path . 'part.tmp';
    \Bitrix\Main\IO\File::putFileContents($partPath, 'Unit 0145.');
    $part = [
        'code' => 'default.ch0.0.chs1',
        'tmp_name' => $partPath,
        'type' => 'text/plain',
        'size' => 10,
        'error' => UPLOAD_ERR_OK,
    ];
    $result = File::checkFile($part, $file, ['path' => $path]);
    if ($result->isSuccess())
    {
        $result = $file->saveFile($part, new Storage(), $package->getCopies());
    }

    $tmpName = substr($file->getFile('default')['tmp_name'], strlen(\CTempFile::GetAbsoluteRoot()));
    $url = File::getUrlFromRelativePath($tmpName);
    echo (new Uri($url))->getPath(), PHP_EOL;

    var_dump(File::getUrlFromRelativePath('/missing/default'));
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
/bitrix/tools/upload.php
bool(false)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

Если в настройках задан другой `entryPointUrl`, первая строка вывода отличается.

## Смотрите также

- [File::viewFile](view-file.md)
- [File::getFile](get-file.md)
