---
title: Получить метаданные и HTML по адресу UrlPreview::getMetadataAndHtmlByUrl
description: Метод UrlPreview::getMetadataAndHtmlByUrl возвращает метаданные адреса, а для внутренней страницы добавляет к ним HTML-код предпросмотра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getMetadataAndHtmlByUrl` возвращает метаданные адреса. Для внутренней страницы сайта метод добавляет к записи готовый HTML-код предпросмотра.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getMetadataAndHtmlByUrl($url, $addIfNew = true, $reuseExistingMetadata = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес страницы или файла |
| addIfNew | `bool` | Загружать и сохранять метаданные, если записи нет. По умолчанию — `true` |
| reuseExistingMetadata | `bool` | Читать сохраненную запись. По умолчанию — `true` |

## Возвращаемое значение

Массив метаданных или `false`. Для записи типа `TYPE_DYNAMIC` в массиве появляется ключ `HTML` с кодом предпросмотра. Записи типов `TYPE_STATIC` и `TYPE_FILE` метод возвращает без ключа `HTML`.

## Особенности

Метаданные метод получает через [getMetadataByUrl](get-metadata-by-url.md), поэтому правила загрузки и повторного чтения записи те же.

Для внутренней страницы метод вызывает [getDynamicPreview](get-dynamic-preview.md). Если обработчик не вернул разметку, метод возвращает `false`.

## Примеры

**Пример.** Код запрашивает метаданные внешнего адреса и проверяет, есть ли в массиве ключ `HTML`:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://www.bitrix24.ru/';
$metadata = false;
try
{
	$metadata = UrlPreview::getMetadataAndHtmlByUrl($url);

	echo 'id: ' . var_export($metadata['ID'], true) . PHP_EOL;
	echo 'type: ' . var_export($metadata['TYPE'], true) . PHP_EOL;
	echo 'title: ' . var_export($metadata['TITLE'], true) . PHP_EOL;
	echo 'has html key: ' . var_export(isset($metadata['HTML']), true) . PHP_EOL;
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
id: 28
type: 'S'
title: 'Битрикс24: 5 важных инструментов для бизнеса'
has html key: false
deleted: 28
```

Ключа `HTML` в массиве нет: запись внешней страницы имеет тип `TYPE_STATIC`, а ключ появляется только у записи `TYPE_DYNAMIC`.

## Смотрите также

- [getMetadataByUrl](get-metadata-by-url.md)
- [getDynamicPreview](get-dynamic-preview.md)
