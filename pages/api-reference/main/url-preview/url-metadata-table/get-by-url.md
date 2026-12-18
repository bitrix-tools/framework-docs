---
title: Получить метаданные по адресу UrlMetadataTable::getByUrl
description: Метод UrlMetadataTable::getByUrl возвращает последнюю запись с точным совпадением адреса или false, если записи нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlMetadataTable::getByUrl` возвращает запись метаданных для адреса. Класс `UrlPreview` вызывает его, чтобы проверить, есть ли у ссылки сохраненные метаданные.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlMetadataTable`:

```php
public static function getByUrl($url)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес страницы или файла. Метод сравнивает его с полем `URL` строгим равенством |

## Возвращаемое значение

Массив записи со всеми полями или `false`, если записей с таким адресом нет. Метод выбирает одну запись, поэтому возвращает массив, а не коллекцию.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Запрос ORM не удалось построить по переданным параметрам |

## Особенности

Метод сортирует записи по `ID` по убыванию и берет одну запись. Поэтому при нескольких записях с одним адресом возвращается последняя созданная.

Адрес метод сравнивает без подготовки. Приводить адрес к нижнему регистру и добавлять схему должен вызывающий код, класс `UrlPreview` делает это отдельно.

## Примеры

**Пример.** Код добавляет две записи с одним адресом, находит последнюю и удаляет обе:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://example.ru/demo-preview';
$ids = [];

try
{
    $first = UrlMetadataTable::add([
        'URL' => $url,
        'TYPE' => UrlMetadataTable::TYPE_TEMPORARY,
    ]);
    $ids[] = $first->getId();

    $second = UrlMetadataTable::add([
        'URL' => $url,
        'TYPE' => UrlMetadataTable::TYPE_STATIC,
    ]);
    $ids[] = $second->getId();

    $metadata = UrlMetadataTable::getByUrl($url);
    echo $metadata['TYPE'] . PHP_EOL;
    echo 'last: ' . var_export((int)$metadata['ID'] === (int)$second->getId(), true);
}
finally
{
    foreach ($ids as $id)
    {
        UrlMetadataTable::delete($id);
    }
}
```

Код выведет:

```text
S
last: true
```

## Смотрите также

- [UrlPreview::getMetadataByUrl](../url-preview/get-metadata-by-url.md)
- [UrlMetadataTable](index.md)
