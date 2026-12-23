---
title: File — файл в загрузчике Uploader
description: 'Класс Bitrix\Main\UI\Uploader\File хранит данные загружаемого файла, собирает его из частей во временном каталоге, отдает и удаляет.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Uploader`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `File` описывает один файл, который браузер загружает через `Bitrix\Main\UI\Uploader\Uploader`. Объект хранит имя, размер, копии, статусы и ошибки файла между запросами.

Обычно код приложения не создает объекты `File`. Создайте объект `Uploader`, назначьте обработчик события `onFileIsUploaded` и вызовите `checkPost`. Загрузчик сам проверит запрос, соберет файл и передаст его данные обработчику. Готовый пример — в статье [Загрузка файлов Uploader](../../../../../ui/uploader.md).

Используйте класс напрямую, если вы:

- разбираете данные файла в обработчике загрузки,
- пишете свое хранилище с интерфейсом [Storable](../storable/index.md),
- удаляете или отдаете временный файл своим кодом,
- выводите текст ошибки PHP по ее коду.

В модуле `ui` есть другой загрузчик — расширение `ui.uploader` с контроллером `Bitrix\UI\FileUploader\UploaderController`. Он подходит, когда права на загрузку и просмотр проверяет ваш контроллер. Класс `File` в нем не участвует. Как выбрать механизм — в статье [Загрузчик файлов ui.uploader](../../../../../ui/ui-uploader.md).

Класс [FileRemoved](../file-removed/index.md) описывает файл, который пользователь убрал из поля. Для работы с файлами на диске используйте [IO\File](../../../io/file/index.md).

## Как загрузчик обрабатывает файл {#lifecycle}

Для каждого файла в запросе класс `Package` выполняет шаги:

1. Создает объект [конструктором](construct.md). Конструктор вычисляет хеш, привязывает его к полю загрузки в сессии и восстанавливает данные прошлых запросов.
2. Проверяет файл или его часть методом [checkFile](check-file.md).
3. Сохраняет файл или часть методом [saveFile](save-file.md). Метод обращается к хранилищу `Storage` или `CloudStorage`.
4. Когда приняты все копии, задает статус `executed` и вызывает обработчики `onFileIsUploaded`.
5. Записывает изменения обработчиков методом [fromArray](from-array.md).

Если на шагах 1–4 возникла ошибка, загрузчик добавляет ее к файлу методом [addError](add-error.md).

### Как файл приходит частями {#chunks}

Браузер делит большой файл на части и отправляет их отдельными запросами. Место части в файле задает ее код:

```text
default.ch1.5.chs2
```

| Фрагмент кода | Описание |
| --- | --- |
| `default` | Код копии. Копия `default` — исходный файл |
| `ch1` | Номер части, отсчет с нуля |
| `5` | Смещение части от начала файла в байтах |
| `chs2` | Общее число частей |

Хранилище записывает каждую часть в общий файл по ее смещению, поэтому части могут прийти в любом порядке. Объект отмечает полученные части в ключе `chunks` копии. Когда их число совпадает с общим, копия получает статус `uploaded`. Когда загружены все копии, файл получает такой же статус.

### Где лежат данные {#storage}

Временный каталог загрузки содержит отдельный каталог для каждого файла. Имя каталога — хеш файла.

| Путь | Описание |
| --- | --- |
| `<path>/<хеш>/.log` | Журнал с данными объекта |
| `<path>/<хеш>/default` | Исходный файл без расширения |
| `<path>/<хеш>/<код копии>` | Другая копия, например `preview` |

Загрузчик `Uploader` хранит временные файлы 12 часов. Чтобы не потерять файл, сохраните его в обработчике, например методом `CFile::SaveFile`.

## Что проверяет класс, а что — ваш код {#security}

| Метод | Что проверяет класс | Что проверить самостоятельно |
| --- | --- | --- |
| [checkFile](check-file.md#security) | Источник файла, заявленный размер, имя, тип и расширение | Идентификатор сессии, права, размер и содержимое собранного файла |
| [viewFile](view-file.md#security) | Привязку файла к полю в сессии | Права на объект, путь к каталогу |
| [deleteFile](delete-file.md#security), [deleteCache](delete-cache.md#security) | Привязку файла к полю в сессии | Идентификатор сессии, права на объект, путь к каталогу |
| [view](view.md#security) | Только то, что файл открылся | Права, источник данных в `tmp_name` |
| [createCanvas](create-canvas.md#security) | Поддерживается ли формат изображения | Пути к исходному файлу и копии, размеры изображения |
| [http](http.md) | То, что адрес не ведет во внутреннюю сеть | Список разрешенных сайтов |

Если вы работаете через `Uploader::checkPost`, загрузчик сам проверяет идентификатор сессии при загрузке и удалении, а также задает путь к каталогу. Права пользователя проверяйте до вызова `checkPost`.

## Методы класса {#methods}

### Создать и сохранить

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект файла или восстанавливает его из журнала | |
| [initHash](init-hash.md) | Вычисляет хеш файла | |
| [checkFile](check-file.md) | Проверяет источник, размер и тип файла или его части | |
| [saveFile](save-file.md) | Сохраняет файл или его часть во временный каталог | |
| [createCanvas](create-canvas.md) | Создает уменьшенную копию изображения | |
| [http](http.md) | Возвращает HTTP-клиент загрузчика | |

### Прочитать и изменить данные

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор файла из запроса | |
| [getHash](get-hash.md) | Возвращает хеш файла | |
| [getName](get-name.md) | Возвращает имя файла | |
| [getSize](get-size.md) | Возвращает размер, который указал браузер | |
| [getType](get-type.md) | Возвращает MIME-тип, который указал браузер | |
| [getFile](get-file.md) | Возвращает данные копии | |
| [setFile](set-file.md) | Записывает данные копии | |
| [toArray](to-array.md) | Возвращает все данные файла | |
| [fromArray](from-array.md) | Заменяет все данные файла | |
| [saveLog](save-log.md) | Сохраняет данные в журнал | |
| [merge](merge.md) | Объединяет вложенные массивы | |

### Работать со статусами

| Метод | Описание | С версии |
| --- | --- | --- |
| [setUploadStatus](set-upload-status.md) | Задает статус загрузки | |
| [isUploaded](is-uploaded.md) | Проверяет, загружен ли файл | |
| [setExecuteStatus](set-execute-status.md) | Задает статус обработки | |
| [isExecuted](is-executed.md) | Проверяет, обработан ли файл | |

### Работать с ошибками

| Метод | Описание | С версии |
| --- | --- | --- |
| [addError](add-error.md) | Добавляет ошибку | |
| [hasError](has-error.md) | Проверяет, есть ли ошибки | |
| [getErrorCollection](get-error-collection.md) | Возвращает коллекцию ошибок | |
| [getErrorMessage](get-error-message.md) | Возвращает текст всех ошибок | |
| [getUploadErrorMessage](get-upload-error-message.md) | Возвращает текст ошибки PHP по коду | |

### Отдать и удалить

| Метод | Описание | С версии |
| --- | --- | --- |
| [viewFile](view-file.md) | Отдает временный файл по хешу и завершает скрипт | |
| [view](view.md) | Отдает файл по данным копии и завершает скрипт | |
| [getUrlFromRelativePath](get-url-from-relative-path.md) | Возвращает адрес просмотра временного файла | |
| [deleteFile](delete-file.md) | Удаляет временный файл со всеми копиями | |
| [deleteCache](delete-cache.md) | Удаляет журнал файла | |

## Наследник класса {#extend}

Класс `Package` создает именно `File`, поэтому наследника нельзя подключить к загрузчику без своей версии `Package`. Чтобы изменить данные файла, используйте обработчики событий.

Наследнику доступны защищенные свойства:

| Свойство | Описание |
| --- | --- |
| `$package` | Пакет, в котором пришел файл |
| `$data` | Данные файла, которые возвращает метод [toArray](to-array.md) |
| `$errorCollection` | Коллекция ошибок |
| `$http` | Статическое свойство с общим HTTP-клиентом. Метод [http](http.md) создает клиент при первом вызове и запрещает ему запросы на внутренние адреса |

Наследник может вызывать защищенные статические методы:

| Метод | Что делает |
| --- | --- |
| `getFromCache($hash, $path)` | Читает данные файла из журнала. Если журнала нет, возвращает `false` |
| `setIntoCache($hash, $path, $data)` | Создает каталог файла и записывает журнал |
| `arrayWalkRecursive(array $array)` | Убирает из массива объекты на всех уровнях вложенности |
| `getChunkKey($chunksCount, $chunkNumber)` | Строит ключ части, например `p0001` |

## Примеры

**Пример.** Обработчик `onFileIsUploaded` получает данные файла, проверяет фактический размер и добавляет свой ключ. Код сам вызывает обработчик и передает ему данные объекта `File` так же, как класс `Package`:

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

try
{
    $handler = static function (string $hash, array &$fileArray, &$log, &$cidLog, &$error): bool
    {
        $copy = $fileArray['files']['default'];
        if (!is_file($copy['tmp_name']) || filesize($copy['tmp_name']) > 1024)
        {
            $error = 'Файл не найден или больше 1 КБ';

            return false;
        }

        // Здесь рабочий код сохраняет файл, например методом CFile::SaveFile
        $fileArray['is_checked'] = true;

        return true;
    };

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

    if ($result->isSuccess() && $file->isUploaded())
    {
        $fileArray = $file->toArray();
        $log = $cidLog = [];
        $error = '';
        if ($handler($file->getHash(), $fileArray, $log, $cidLog, $error))
        {
            $file->fromArray($fileArray);
        }
    }

    var_dump($file->toArray()['is_checked']);
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет `bool(true)`.

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

Обработчик должен вернуть `true`. Если он вернул `false`, `null` или не вернул ничего, загрузчик добавит файлу ошибку с кодом `BXU350.1`.

## Смотрите также

- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
- [Загрузчик файлов ui.uploader](../../../../../ui/ui-uploader.md)
- [FileInputUtility](../../file-input-utility/index.md)
- [FileRemoved](../file-removed/index.md)
- [Storable](../storable/index.md)
