---
title: Получить данные копии File::getFile
description: Метод File::getFile возвращает данные одной копии файла по ее коду.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getFile` возвращает данные одной копии файла. Копия `default` — исходный файл. Параметр `copies` класса `Uploader` задает другие коды, например `preview`.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function getFile($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает код копии, например `default` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив с данными копии. Если копия `default` еще не пришла, массив пустой. Если копии с таким кодом нет, метод возвращает `null`.

После загрузки в массиве есть ключи:

| Ключ | Описание |
| --- | --- |
| `name` | Имя файла из [getName](get-name.md) |
| `code` | Код копии |
| `tmp_name` | Полный путь к временному файлу. Для файла в облаке — его адрес |
| `size` | Размер в байтах. Для файла, который пришел частями, — размер, который указал браузер. Для файла по ссылке — размер из ответа внешнего сервера |
| `type` | MIME-тип, который указал браузер. Для файла по ссылке — тип, который указал внешний сервер |
| `uploadStatus` | Статус копии — `uploaded` |
| `url` | Адрес просмотра на основе адреса текущего запроса |
| `~url` | Адрес просмотра через служебную страницу `/bitrix/tools/upload.php` |
| `sizeFormatted` | Размер с единицей измерения, например `10 Б` |

Хранилище `CloudStorage` может добавить ключи `width`, `height`, `file_size` и `bucketId`.

Пока пришли не все части, массив содержит ключи:

- `name`, `code` и `type`,
- `uploadStatus` со значением `inprogress`,
- `count` с числом частей,
- `chunks` со сведениями о полученных частях.

## Особенности

Ключ `tmp_name` раскрывает путь на сервере. Не возвращайте массив браузеру целиком. Отдавайте только нужные ключи.

## Примеры

**Пример.** Код записывает данные копии `preview` и читает их, а затем запрашивает копию, которой нет:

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
    $file->setFile('preview', ['name' => 'passport.txt', 'size' => 4]);

    var_dump($file->getFile('preview')['size']);
    var_dump($file->getFile('thumbnail'));
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
int(4)
NULL
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::setFile](set-file.md)
- [File::saveFile](save-file.md)
- [File::toArray](to-array.md)
