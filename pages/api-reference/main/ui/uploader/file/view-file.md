---
title: Отдать временный файл по хешу File::viewFile
description: Метод File::viewFile отдает браузеру временный файл, если он привязан к полю загрузки в текущей сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::viewFile` находит временный файл по хешу, отдает его браузеру и завершает скрипт. Класс `Uploader` вызывает его, если браузер запросил режим `view`.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function viewFile($cid, $hash, $path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cid\* | `string` | Задает идентификатор поля загрузки `CID` |
| hash\* | `string` | Задает хеш файла. Чтобы получить другую копию, добавьте ее код через подчеркивание — `<хеш>_preview`. Без кода метод отдает копию `default` |
| path\* | `string` | Задает путь к временному каталогу загрузки с косой чертой в конце |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает. Если файл найден, метод отправляет ответ и завершает выполнение скрипта. Если хеш не привязан к `CID`, копии нет или файл уже удален с диска, метод ничего не выводит, и выполнение скрипта продолжается. В этом случае верните статус `404`.

## Особенности

- Если временный каталог лежит внутри корня сайта, метод отдает файл через `CFile::ViewByUser`, иначе — через [view](view.md). Константа `BX_TEMPORARY_FILES_DIRECTORY` задает каталог вне корня сайта.
- Браузер получает файл как вложение для скачивания.
- Не используйте подчеркивание в кодах копий. Метод берет код до следующего подчеркивания и не найдет копию `my_copy`.
- Адрес из ключа `url` содержит код копии в отдельном параметре `copy`. Класс `Uploader` не читает этот параметр и по такому адресу отдает копию `default`. Для другой копии передайте в параметре `hash` запроса значение `<хеш>_<код копии>`.

### Что проверить перед вызовом {#security}

Метод проверяет, что хеш привязан к `CID` в сессии текущего пользователя, поэтому не отдаст файл из другой сессии. Остальное проверяет ваш код:

- право пользователя на объект, если поле загрузки относится к закрытым данным,
- путь `path` — задайте его в коде и не берите из запроса.

## Примеры

**Пример.** Код загружает файл из одной части и отдает его по хешу:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Uploader\File;
use Bitrix\Main\UI\Uploader\Package;
use Bitrix\Main\UI\Uploader\Storage;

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

// viewFile завершает скрипт, поэтому временный каталог удаляет функция завершения
register_shutdown_function(static fn() => Directory::deleteDirectory($path));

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

// Метод сам проверит, что файл привязан к полю в этой сессии
File::viewFile($package->getCid(), $file->getHash(), $path);

// Сюда код попадет, только если файл не найден
\CHTTP::SetStatus('404 Not Found');
```

В консоли код выведет содержимое файла — `Unit 0145.`. Браузер вместо страницы получит файл `passport.txt` для скачивания.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект, а браузер получает файл отдельным запросом.

## Смотрите также

- [File::view](view.md)
- [File::deleteFile](delete-file.md)
- [FileInputUtility::checkFile](../../file-input-utility/check-file.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
