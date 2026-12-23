---
title: Получить все данные файла File::toArray
description: Метод File::toArray возвращает все данные файла вместе с копиями и статусами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::toArray` возвращает все данные файла массивом. Класс `Package` передает этот массив обработчикам `onFileIsUploaded` и включает в ответ загрузчика.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив:

| Ключ | Описание |
| --- | --- |
| `hash` | Хеш файла |
| `id` | Идентификатор файла из запроса |
| `uploadStatus` | Статус загрузки — `null` у нового файла, `uploaded` у загруженного |
| `executeStatus` | Статус обработки — `null` у нового файла, `executed` после вызова обработчиков |
| `name` | Имя файла из запроса |
| `type` | MIME-тип из запроса |
| `size` | Размер в байтах из запроса |
| `files` | Массив копий. Ключ — код копии, значение — данные копии. Их описание — на странице [getFile](get-file.md) |

Массив содержит и другие ключи, если они пришли в запросе вместе с файлом или их добавил обработчик.

## Особенности

- Не доверяйте ключам, которые пришли из запроса. Если обработчик ищет в массиве свой ключ, например идентификатор сохраненного файла, он должен всегда записывать значение сам.
- Копии содержат пути на сервере в ключе `tmp_name`. Перед отправкой браузеру передайте массив в статический метод `Uploader::prepareData`. Он удаляет `tmp_name` и убирает теги из текстов ошибок.
- Если [конструктор](construct.md) не нашел журнал у файла, который уже привязан к полю, метод возвращает `false`.

## Примеры

**Пример.** Код выводит ключи и статус нового файла. Ключ `comment` пришел вместе с файлом:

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
    'comment' => 'First page',
]);

try
{
    echo implode(', ', array_keys($file->toArray())), PHP_EOL;
    var_dump($file->toArray()['uploadStatus']);
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
hash, id, uploadStatus, executeStatus, name, type, size, files, comment
NULL
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::fromArray](from-array.md)
- [File::getFile](get-file.md)
