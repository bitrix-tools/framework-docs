---
title: Создать объект файла File::__construct
description: Конструктор класса File создает объект файла из запроса загрузки или восстанавливает его данные из журнала.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `File::__construct` создает объект для одного файла пакета. Если этот файл уже приходил в прошлых запросах, конструктор восстанавливает данные из журнала во временном каталоге.

При загрузке через `Uploader` класс `Package` сам создает объект. Вызывайте конструктор сами, только если пишете свой обработчик пакета.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function __construct($package, array $file)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| package\* | `Package` | Задает пакет, в котором пришел файл. Объект берет из него идентификатор поля `CID` и путь к временному каталогу |
| file\* | `array` | Задает данные файла из запроса. Ключи описаны ниже |

Сигнатура объявляет тип только у параметра `file`. Тип параметра `package` описывает назначение аргумента.

Ключи массива `file`:

| Ключ | Описание |
| --- | --- |
| `id` | Идентификатор файла в форме. Метод [initHash](init-hash.md) вычисляет по нему хеш |
| `name` | Имя файла |
| `type` | MIME-тип, который указал браузер |
| `size` | Размер в байтах, который указал браузер |

Конструктор сохраняет остальные ключи в данных объекта без изменений. Исключение — ключи `hash`, `uploadStatus`, `executeStatus` и `files`. Конструктор не берет их из параметра, а задает сам.

## Особенности

Конструктор проверяет, привязан ли хеш файла к `CID` в сессии. От этого зависит, откуда он берет данные и какое событие вызывает:

| Хеш в сессии | Откуда данные | Событие |
| --- | --- | --- |
| Не привязан | Из параметра `file` | `onFileIsStarted` |
| Привязан | Из журнала во временном каталоге | `onFileIsContinued` |

Обработчик события получает хеш, а по ссылке — данные файла и текст ошибки. Обработчик должен вернуть `true`. Если он вернул `false`, `null` или не вернул ничего, конструктор добавляет ошибку с кодом `BXU350.1` и не вызывает следующие обработчики.

Конструктор привязывает хеш к `CID`, но не записывает журнал. Если создать второй объект того же файла до первой записи журнала, вместо данных он получит `false`. Чтобы этого не случилось, после создания объекта вызовите [saveLog](save-log.md) или метод, который сам записывает журнал, например [setUploadStatus](set-upload-status.md).

Конструктор не проверяет размер, тип и имя файла. Чтобы проверить их, вызовите метод [checkFile](check-file.md).

## Примеры

**Пример.** Код создает объект нового файла, записывает журнал и создает второй объект для того же файла. Второй объект восстанавливает статус из журнала:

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

    $sameFile = new File($package, [
        'id' => 'unit_passport',
        'name' => 'passport.txt',
        'type' => 'text/plain',
        'size' => 10,
    ]);

    var_dump($sameFile->toArray()['uploadStatus']);
    var_dump($sameFile->getHash() === $file->getHash());
}
finally
{
    // Каждый объект добавил в сессию свою запись хеша
    File::deleteCache($package, ['id' => 'unit_passport']);
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
string(10) "inprogress"
bool(true)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::initHash](init-hash.md)
- [File::checkFile](check-file.md)
- [File::saveFile](save-file.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
