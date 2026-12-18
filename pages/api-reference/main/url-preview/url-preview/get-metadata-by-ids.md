---
title: Получить метаданные по идентификаторам UrlPreview::getMetadataByIds
description: Метод UrlPreview::getMetadataByIds возвращает записи метаданных по списку идентификаторов без HTML-кода предпросмотра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getMetadataByIds` возвращает метаданные для списка идентификаторов. HTML-код предпросмотра и проверку доступа метод не выполняет.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getMetadataByIds(array $ids)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ids\* | `array` | Идентификаторы записей метаданных |

## Возвращаемое значение

Массив записей, где ключ — идентификатор записи. Метод возвращает `false`, если предпросмотр выключен. Пустой массив означает, что подходящих записей нет.

## Особенности

Записи типа `TYPE_TEMPORARY` в выборку не попадают.

Права пользователя метод не проверяет. Для проверки доступа используйте [getMetadataAndHtmlByIds](get-metadata-and-html-by-ids.md) или [checkDynamicPreviewAccess](check-dynamic-preview-access.md).

Если у статической записи истекла дата `DATE_EXPIRE`, метод обновляет метаданные. Когда обновление не удалось, запись в результат не попадает.

## Примеры

**Пример.** Код сохраняет метаданные внешней страницы, запрашивает запись по идентификатору и удаляет ее:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$metadata = false;
try
{
	$metadata = UrlPreview::getMetadataByUrl('https://www.bitrix24.ru/');
	$id = (int)$metadata['ID'];

	$result = UrlPreview::getMetadataByIds([$id]);

	echo 'id: ' . var_export($id, true) . PHP_EOL;
	echo 'keys: ' . var_export(array_keys($result), true) . PHP_EOL;
	echo 'title: ' . var_export($result[$id]['TITLE'], true) . PHP_EOL;
}
finally
{
	if (is_array($metadata) && isset($metadata['ID']))
	{
		UrlMetadataTable::delete($metadata['ID']);
		echo 'deleted: ' . var_export($metadata['ID'], true) . PHP_EOL;
	}
}
```

Код выведет:

```text
id: 29
keys: array (
  0 => 29,
)
title: 'Битрикс24: 5 важных инструментов для бизнеса'
deleted: 29
```

Ключ массива — идентификатор записи.

## Смотрите также

- [getMetadataAndHtmlByIds](get-metadata-and-html-by-ids.md)
- [UrlMetadataTable::getByUrl](../url-metadata-table/get-by-url.md)
