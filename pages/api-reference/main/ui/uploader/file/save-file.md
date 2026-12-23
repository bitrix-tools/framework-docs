---
title: Сохранить файл или его часть File::saveFile
description: Метод File::saveFile сохраняет файл или его часть во временный каталог и собирает файл из частей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::saveFile` сохраняет во временный каталог файл или одну его часть. Когда пришли все части всех копий, метод ставит файлу статус `uploaded`.

Вызывайте метод только после успешной проверки методом [checkFile](check-file.md). Метод проверки разбирает код части и добавляет в массив ключи, которые нужны для сборки.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function saveFile(&$file, Storable $storage, array $copies)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| file\* | `array` | Задает массив с данными файла или части. Метод получает его по ссылке. Ключи описаны ниже |
| storage\* | `Storable` | Задает хранилище, которое записывает файл. Обычно это объект `Storage` или `CloudStorage` из пакета |
| copies\* | `array` | Задает копии, которые нужно принять. Ключ — код копии, значение — массив с ее размерами. Укажите в массиве и копию `default` |

Сигнатура не объявляет тип параметра `file`. Тип в таблице описывает назначение аргумента.

Ключи массива `file`:

| Ключ | Описание |
| --- | --- |
| `code` | Код копии |
| `tmp_name` | Путь к файлу, который принял PHP |
| `type` | MIME-тип |
| `size` | Размер файла или части в байтах |
| `error` | Код ошибки PHP |
| `tmp_url` | Адрес, по которому хранилище скачает файл. Ключ нужен только для загрузки по ссылке |
| `~size`, `~name`, `~type` | Размер, имя и тип всего файла, которые указал браузер. Метод [checkFile](check-file.md) добавляет эти ключи |
| `chunkId`, `number`, `start`, `count` | Ключ части, ее номер, смещение в байтах и число частей. Метод [checkFile](check-file.md) добавляет эти ключи |

## Возвращаемое значение

Метод возвращает объект [Result](../../../result/index.md). Метод [isSuccess](../../../result/is-success.md) этого объекта возвращает `false`, если:

- код копии не `default` и его нет в `copies`,
- хранилище не сохранило файл.

Если хранилище не сохранило файл, результат содержит первую ошибку хранилища.

Если файл уже загружен, метод сразу возвращает успешный результат и ничего не записывает.

## Особенности

- Объект `Storage` принимает целый файл функцией `move_uploaded_file`. Если целый файл пришел не через форму, объект не сохранит его и вернет ошибку `BXU347.2.4`. Объект дописывает часть файла в общий файл, а затем удаляет эту часть.
- Для каждой загруженной копии метод добавляет ключи `url`, `~url` и `sizeFormatted`. Описание ключей — на странице [getFile](get-file.md).
- Для загрузки частями метод вызывает у хранилища `flushDescriptor`. Интерфейс [Storable](../storable/index.md) не объявляет этот метод. Свое хранилище наследуйте от `Storage` или добавьте в него `flushDescriptor`, иначе загрузка частями завершится ошибкой PHP.
- Метод не вызывает событие `onFileIsUploaded`. Это делает класс `Package`.
- Метод записывает журнал после каждой части.

## Примеры

**Пример.** Код принимает файл двумя частями и выводит статус после каждой части, а затем содержимое собранного файла:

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
    $storage = new Storage();

    // Две части файла, как их присылает браузер
    $parts = [
        'default.ch0.0.chs2' => 'Hello',
        'default.ch1.5.chs2' => 'World',
    ];
    foreach ($parts as $code => $content)
    {
        $partPath = $path . 'part.tmp';
        \Bitrix\Main\IO\File::putFileContents($partPath, $content);

        $part = [
            'code' => $code,
            'tmp_name' => $partPath,
            'type' => 'text/plain',
            'size' => strlen($content),
            'error' => UPLOAD_ERR_OK,
        ];
        $result = File::checkFile($part, $file, ['path' => $path]);
        if ($result->isSuccess())
        {
            $result = $file->saveFile($part, $storage, $package->getCopies());
        }
        var_dump($result->isSuccess(), $file->isUploaded());
    }

    echo file_get_contents($file->getFile('default')['tmp_name']);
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
bool(true)
bool(true)
HelloWorld
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::checkFile](check-file.md)
- [File::getFile](get-file.md)
- [File::isUploaded](is-uploaded.md)
- [Storable](../storable/index.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
