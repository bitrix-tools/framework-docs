---
title: Проверить файл или его часть File::checkFile
description: Метод File::checkFile проверяет источник, размер и тип файла или его части и готовит данные для сохранения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::checkFile` проверяет файл или его часть перед сохранением. Он сверяет источник, размер, тип и расширение, а затем разбирает код части. После успешной проверки передайте массив `file` в метод [saveFile](save-file.md).

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function checkFile(&$file, File $f, $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file\* | `array` | Задает массив с данными файла или части. Метод получает его по ссылке и дополняет |
| f\* | `File` | Задает объект файла. Метод берет из него имя, размер и тип, которые указал браузер |
| params\* | `array` | Задает ограничения. Ключи описаны ниже |

Сигнатура объявляет тип только у параметра `f`. Остальные типы описывают назначение аргументов.

Ключи массива `params`:

| Ключ | Описание |
| --- | --- |
| `path` | Путь к временному каталогу загрузки. Обязателен для файла с ключом `tmp_name` |
| `uploadMaxFilesize` | Предельный размер файла в байтах. По умолчанию — `0`, без ограничения |
| `allowUpload` | Вид файлов. `I` — только изображения, `F` — только расширения из `allowUploadExt`. С другим значением метод не ограничивает тип |
| `allowUploadExt` | Расширения через запятую для режима `F`. Если список пуст, метод не ограничивает расширения |

## Возвращаемое значение

Метод возвращает объект [Result](../../../result/index.md). Если проверка не прошла, объект содержит ошибку:

| Код | Причина |
| --- | --- |
| `BXU347.2.9<n>` | PHP принял файл с ошибкой. Число `<n>` — код `UPLOAD_ERR_*` |
| `BXU347.2` | Файл по адресу из ключа `tmp_url` недоступен |
| `BXU347.2.8` | Нет облачного хранилища с идентификатором из ключа `bucketId` |
| `BXU347.2.7` | Файла нет. Другая причина — PHP не принимал файл из формы, и файл лежит вне каталога `path` |
| `BXU347.3` | Не подходит размер, имя, тип или расширение |

## Особенности

- Метод дополняет массив `file` ключами `~size`, `~name` и `~type` с данными, которые указал браузер.
- Для кода вида `default.ch1.5.chs2` метод оставляет в `code` имя копии и добавляет ключи `number`, `start`, `count` и `chunkId`. Описание формата — в разделе [Как файл приходит частями](index.md#chunks).
- Метод `CFile::CheckFile` проверяет имя файла. Он отклоняет недопустимые имена, например `.htaccess`. Если не задать список расширений, он не отклоняет файлы скриптов, например `.php`. Чтобы принимать только нужные файлы, задайте `allowUpload` со значением `F` и список расширений в `allowUploadExt`.
- Если в массиве есть ключ `tmp_url`, метод отправляет запрос `HEAD` через клиент [http](http.md). Укажите в ключе полный адрес с протоколом `http` или `https`. Хранилище `Storage` не скачивает файлы по другим адресам.

### Что проверить перед вызовом {#security}

Метод не проверяет идентификатор сессии и права пользователя. Перед вызовом выполните действия:

1. Проверьте `sessid` функцией `check_bitrix_sessid` и право пользователя загружать файлы.
2. Соберите массив `file` из данных, которые принял PHP, например из `$_FILES`. Не берите `tmp_name` и `bucketId` из параметров POST.
3. Не передавайте `tmp_url` из запроса, если загрузка по ссылке не нужна. Если нужна, разрешите только полные адреса с протоколом `https`, которые ведут на сайты из вашего списка. Отключите перенаправления, как описано на странице [http](http.md).
4. Задайте `params` в коде или подпишите их, как это делает `FileInputReceiver`.

При загрузке через `Uploader` класс `Package` сам собирает массив `file`, поэтому изменить массив до проверки нельзя. В этом случае проверьте загруженный файл в обработчике `onFileIsUploaded`.

### Что проверить после загрузки {#after-upload}

Метод берет размер и тип всего файла из запроса, потому что при загрузке частями всего файла еще нет. Перед тем как сохранить собранный файл, проверьте:

- имя — оно не должно быть пустым, а расширение должно быть в вашем списке,
- наличие файла по пути из `tmp_name` — функцией `is_file`,
- фактический размер — функцией `filesize`,
- тип содержимого — методом [IO\File::getContentType](../../../io/file/get-content-type.md), для изображений — методом `CFile::CheckImageFile`.

Если загрузчик перенес файл в облако, ключ `tmp_name` содержит адрес, и эти проверки к нему не подходят. В этом случае сначала сохраните файл через `CFile`, а затем проверьте его. Чтобы создать локальную копию для проверки, передайте идентификатор файла в метод `CFile::MakeFileArray`.

## Примеры

**Пример.** Код дважды проверяет единственную часть файла с разными списками расширений. Затем он сохраняет ее, сверяет размер собранного файла с предельным и выводит тип:

```php
<?php
use Bitrix\Main\IO;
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

try
{
    $maxSize = 1024;
    $partPath = $path . 'part.tmp';
    IO\File::putFileContents($partPath, 'Unit 0145.');

    $part = [
        'code' => 'default.ch0.0.chs1',
        'tmp_name' => $partPath,
        'type' => 'text/plain',
        'size' => 10,
        'error' => UPLOAD_ERR_OK,
    ];

    // Файл с расширением не из списка метод отклоняет
    $result = File::checkFile($part, $file, ['path' => $path, 'allowUpload' => 'F', 'allowUploadExt' => 'pdf']);
    echo $result->getErrors()[0]->getCode(), PHP_EOL;

    $result = File::checkFile($part, $file, [
        'path' => $path,
        'uploadMaxFilesize' => $maxSize,
        'allowUpload' => 'F',
        'allowUploadExt' => 'txt,pdf',
    ]);
    var_dump($result->isSuccess());
    echo $part['code'], ' ', $part['chunkId'], PHP_EOL;

    $file->saveFile($part, new Storage(), $package->getCopies());

    // Проверяем собранный файл, а не данные из запроса
    $tmpName = $file->getFile('default')['tmp_name'];
    var_dump(filesize($tmpName) <= $maxSize);
    echo (new IO\File($tmpName))->getContentType();
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    IO\Directory::deleteDirectory($path);
}
```

Код выведет:

```text
BXU347.3
bool(true)
default p0000
bool(true)
text/plain
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::saveFile](save-file.md)
- [File::http](http.md)
- [File::getUploadErrorMessage](get-upload-error-message.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
