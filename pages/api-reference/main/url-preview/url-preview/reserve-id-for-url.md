---
title: Зарезервировать запись для адреса UrlPreview::reserveIdForUrl
description: Метод UrlPreview::reserveIdForUrl создает временную запись метаданных для адреса или возвращает идентификатор существующей записи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::reserveIdForUrl` резервирует место для метаданных адреса. Если записи с таким адресом нет, метод создает ее с типом `TYPE_TEMPORARY`.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function reserveIdForUrl($url)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес страницы или файла |

## Возвращаемое значение

Идентификатор записи метаданных. Для существующей записи метод возвращает ее идентификатор без создания новой.

## Особенности

Метод не проверяет опцию `url_preview_enable` и работает при выключенном предпросмотре.

Адрес метод сравнивает без подготовки. Приводить адрес к нижнему регистру должен вызывающий код, класс `UrlPreview` делает это отдельно.

Созданная запись не содержит метаданных. Их записывает следующий шаг, например [resolveTemporaryMetadata](resolve-temporary-metadata.md).

## Примеры

**Пример.** Код резервирует запись, читает ее тип и повторно резервирует тот же адрес. В конце запись удаляется:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://example.ru/demo-reserve';
$id = UrlPreview::reserveIdForUrl($url);

try
{
    $row = UrlMetadataTable::getRowById($id);
    echo 'type: ' . $row['TYPE'] . PHP_EOL;

    $again = UrlPreview::reserveIdForUrl($url);
    echo 'same: ' . var_export((int)$id === (int)$again, true);
}
finally
{
    UrlMetadataTable::delete($id);
}
```

Код выведет:

```text
type: T
same: true
```

## Смотрите также

- [resolveTemporaryMetadata](resolve-temporary-metadata.md)
- [getMetadataByUrl](get-metadata-by-url.md)
