---
title: Задать картинку записи UrlPreview::setMetadataImage
description: Метод UrlPreview::setMetadataImage задает картинку записи метаданных и отмечает выбранный вариант среди сохраненных картинок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::setMetadataImage` задает картинку записи метаданных. Если у записи несколько сохраненных картинок, метод отмечает выбранную.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function setMetadataImage($id, $imageUrl)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор записи метаданных. Значение другого типа метод не принимает |
| imageUrl\* | `string` | Адрес картинки. Значение `null` метод принимает, строка другого типа вызывает исключение |

## Возвращаемое значение

`true`, если запись обновилась, и `false`, если обновление не удалось.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Идентификатор записи передан не целым числом или адрес картинки передан не строкой и не `null` |

## Особенности

Если в дополнительных данных записи есть список `IMAGES`, метод ищет адрес в этом списке. При совпадении метод записывает номер картинки в ключ `SELECTED_IMAGE`, а без совпадения удаляет этот ключ.

Размеры и локальную копию картинки метод получает загрузкой по адресу. При выключенной опции `url_preview_save_images` метод сохраняет адрес в поле `IMAGE`, а файл не создает.

## Примеры

**Пример.** Код задает картинку записи со списком сохраненных картинок и показывает отказ для строкового идентификатора. В конце запись удаляется:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = UrlMetadataTable::add([
    'URL' => 'https://example.ru/demo-image',
    'TYPE' => UrlMetadataTable::TYPE_STATIC,
    'EXTRA' => [
        'IMAGES' => [
            'https://example.ru/first.png',
            'https://example.ru/second.png',
        ],
    ],
]);
$id = $result->getId();

try
{
    $updated = UrlPreview::setMetadataImage($id, 'https://example.ru/second.png');
    echo 'updated: ' . var_export($updated, true) . PHP_EOL;

    $row = UrlMetadataTable::getRowById($id);
    echo 'selected: ' . $row['EXTRA']['SELECTED_IMAGE'] . PHP_EOL;

    try
    {
        UrlPreview::setMetadataImage((string)$id, null);
    }
    catch (\Bitrix\Main\ArgumentException $e)
    {
        echo 'error: ' . $e->getMessage();
    }
}
finally
{
    UrlMetadataTable::delete($id);
}
```

Код выведет:

```text
updated: true
selected: 1
error: Id of the metadata must be an integer
```

## Смотрите также

- [showEdit](show-edit.md)
- [UrlMetadataTable](../url-metadata-table/index.md)
