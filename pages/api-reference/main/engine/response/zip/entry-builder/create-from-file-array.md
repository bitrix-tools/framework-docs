---
title: Создать элемент по описанию файла EntryBuilder::createFromFileArray
description: Метод EntryBuilder::createFromFileArray создает элемент-файл zip-архива ответа по массиву описания файла из таблицы файлов. Для облачного файла метод строит локальный адрес.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryBuilder::createFromFileArray` создает элемент архива по массиву описания файла, например из `CFile::GetFileArray`. Используйте метод, если описание файла уже есть. Чтобы создать элемент по ID файла, вызовите метод [createFromFileId](create-from-file-id.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\EntryBuilder`:

```php
public function createFromFileArray(array $fileArray, ?string $path = null): FileEntry
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileArray\* | `array` | Задает описание файла. Ключи описаны ниже |
| path | `string` или `null` | Задает путь файла в архиве, например `docs/units.csv`. По умолчанию — `null`, и метод берет исходное имя файла из ключа `ORIGINAL_NAME`. Пустая строка работает так же, как `null` |

Ключи массива `fileArray`:

| Ключ | Описание |
| --- | --- |
| `ORIGINAL_NAME` | Исходное имя файла. Нужен, если не передали `path` |
| `FILE_SIZE` | Размер файла в байтах. Метод приводит значение к целому числу. Без ключа размер равен `0` |
| `SRC` | Адрес файла. Если ключ пустой, метод получает адрес функцией `CFile::GetFileSRC`. Функция берет адрес от обработчика события `OnGetFileSRC` или строит его по ключам `SUBDIR` и `FILE_NAME` |
| `HANDLER_ID` | ID облачного хранилища. Непустое значение означает, что файл лежит в облаке |

## Возвращаемое значение

Метод возвращает объект [FileEntry](../file-entry/index.md):

| Метод объекта | Значение |
| --- | --- |
| [getPath](../file-entry/get-path.md) | Путь в архиве: `path` или `ORIGINAL_NAME` |
| [getSize](../file-entry/get-size.md) | Размер из `FILE_SIZE` |
| [getServerRelativeUrl](../file-entry/get-server-relative-url.md) | Адрес файла, закодированный методом [Uri::urnEncode](../../../../web/uri/urn-encode.md) |
| [getCrc32](../file-entry/get-crc32.md) | `-` — метод не считает контрольную сумму |

## Особенности

- Метод не проверяет массив и не проверяет, есть ли файл. Если в массиве нет `ORIGINAL_NAME`, а `path` не передали, PHP выбрасывает `TypeError`.
- Для облачного файла с непустым `HANDLER_ID` метод строит локальный адрес вида `/upload/bx_cloud_upload/https.<хост>/<путь>`. Подробнее — в разделе [Облачные файлы](index.md#clouds).
- Для файла не из облака метод берет адрес из `SRC` как есть. Если на сайте задана константа `BX_IMG_SERVER`, функция `CFile::GetFileSRC` добавляет в начало адреса адрес сервера изображений, например `https://img.example.ru/upload/...`. Такой адрес уже не отсчитывается от корня сайта. Он появляется, если метод сам получает адрес при пустом `SRC`, и в описании из `CFile::GetFileArray`, в том числе у элементов из [createFromFileId](create-from-file-id.md).
- Метод не проверяет права пользователя на файл. Проверьте их в действии до вызова.

## Примеры

**Пример.** Код создает элементы для обычного и для облачного файла. Код задает описания файлов массивами, поэтому файлы для примера не нужны:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = new EntryBuilder();

$local = $builder->createFromFileArray(
    [
        'ORIGINAL_NAME' => 'Цены май.csv',
        'FILE_SIZE' => '120',
        'SRC' => '/upload/demo_api/Цены май.csv',
    ]
);
echo $local->getPath() . ' ' . $local->getSize() . ' ' . $local->getServerRelativeUrl() . PHP_EOL;

$cloud = $builder->createFromFileArray(
    [
        'ORIGINAL_NAME' => 'units.csv',
        'FILE_SIZE' => 23,
        'SRC' => 'https://bucket.example.ru/upload/units.csv',
        'HANDLER_ID' => '1',
    ],
    'docs/units.csv'
);
echo $cloud->getPath() . ' ' . $cloud->getServerRelativeUrl();
```

Код выведет:

```text
Цены май.csv 120 /upload/demo_api/%D0%A6%D0%B5%D0%BD%D1%8B%20%D0%BC%D0%B0%D0%B9.csv
docs/units.csv /upload/bx_cloud_upload/https.bucket.example.ru/upload/units.csv
```

Во втором адресе — префикс по умолчанию. Если на сайте изменили настройку `bx_cloud_upload`, префикс будет другим.

## Смотрите также

- [EntryBuilder::createFromFileId](create-from-file-id.md)
- [FileEntry](../file-entry/index.md)
- [Archive::addEntry](../archive/add-entry.md)
