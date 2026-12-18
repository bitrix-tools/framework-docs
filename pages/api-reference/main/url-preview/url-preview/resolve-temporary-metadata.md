---
title: Разобрать временную запись UrlPreview::resolveTemporaryMetadata
description: Метод UrlPreview::resolveTemporaryMetadata заполняет временную запись метаданными адреса и возвращает запись любого типа с готовым предпросмотром.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::resolveTemporaryMetadata` дополняет временную запись метаданными адреса. Запись другого типа метод возвращает как есть, а для внутренней страницы добавляет HTML-код предпросмотра.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function resolveTemporaryMetadata($id, $checkAccess = true, $userId = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор записи метаданных |
| checkAccess | `bool` | Проверять доступ пользователя к внутренней странице. По умолчанию — `true` |
| userId | `int` | Идентификатор пользователя для проверки доступа. Значение `0` означает текущего пользователя |

## Возвращаемое значение

Массив метаданных или `false`. Для записи типа `TYPE_DYNAMIC` массив содержит ключ `HTML`. Метод возвращает `false`, если записи нет, загрузка метаданных не удалась или обработчик внутренней страницы не вернул разметку.

## Особенности

Если загрузить метаданные для временной записи не удалось, метод удаляет эту запись и возвращает `false`. Поэтому повторный вызов на том же идентификаторе уже не найдет запись.

Адрес временной записи метод приводит к нижнему регистру хоста и подставляет схему, если ее нет.

Метод не проверяет опцию `url_preview_enable` для записей типов `TYPE_STATIC` и `TYPE_FILE`: такие записи он возвращает без изменений.

## Примеры

**Пример.** Код создает запись с готовыми метаданными и разбирает ее как временную. В конце запись удаляется:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = UrlMetadataTable::add([
    'URL' => 'https://example.ru/demo-static',
    'TYPE' => UrlMetadataTable::TYPE_STATIC,
]);
$id = $result->getId();

try
{
    $metadata = UrlPreview::resolveTemporaryMetadata($id);
    echo 'type: ' . $metadata['TYPE'] . PHP_EOL;
    echo 'same: ' . var_export((int)$metadata['ID'] === (int)$id, true);
}
finally
{
    UrlMetadataTable::delete($id);
}
```

Код выведет:

```text
type: S
same: true
```

## Смотрите также

- [reserveIdForUrl](reserve-id-for-url.md)
- [getDynamicPreview](get-dynamic-preview.md)
