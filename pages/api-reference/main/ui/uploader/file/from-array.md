---
title: Заменить данные файла File::fromArray
description: Метод File::fromArray заменяет данные файла массивом и записывает их в журнал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::fromArray` заменяет данные файла и записывает их в журнал. Так класс `Package` сохраняет изменения, которые обработчик `onFileIsUploaded` внес в массив файла.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public function fromArray(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает новые данные. Ключи описаны на странице [toArray](to-array.md) |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет массив целиком. Ключи, которых нет в `data`, пропадут. Сначала прочитайте данные методом [toArray](to-array.md), затем измените нужные ключи.
- Значения `id` и `hash` не меняются, даже если в `data` они другие.
- Метод не проверяет данные. Не передавайте в него массив из запроса.

## Примеры

**Пример.** Код добавляет в данные файла новый ключ и пробует заменить идентификатор:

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
    $data = $file->toArray();
    $data['id'] = 'unit_warranty';
    $data['comment'] = 'First page';
    $file->fromArray($data);

    echo $file->getId(), PHP_EOL;
    echo $file->toArray()['comment'];
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
unit_passport
First page
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::toArray](to-array.md)
- [File::saveLog](save-log.md)
