---
title: Проверить наличие метаданных UrlPreview::isUrlCached
description: Метод UrlPreview::isUrlCached проверяет, есть ли метаданные адреса в базе данных или адрес ведет на сам сайт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::isUrlCached` проверяет, есть ли метаданные адреса в базе данных. Внутренний адрес сайта метод считает готовым к предпросмотру без записи в базе.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function isUrlCached($url)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес страницы или файла |

## Возвращаемое значение

`true`, если адрес ведет на текущий сайт или для адреса есть запись метаданных. `false` в остальных случаях, в том числе для пустого адреса.

## Особенности

Метод не проверяет опцию `url_preview_enable`, поэтому отвечает и при выключенном предпросмотре.

Адрес метод приводит к нижнему регистру хоста и подставляет схему, если ее нет. Пустой после подготовки адрес дает `false`.

Адрес без хоста метод считает внутренним.

## Примеры

**Пример.** Код проверяет внешний адрес до и после сохранения метаданных, затем пустой адрес:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://www.bitrix24.ru/';
$metadata = false;
try
{
	echo 'before: ' . var_export(UrlPreview::isUrlCached($url), true) . PHP_EOL;
	$metadata = UrlPreview::getMetadataByUrl($url);
	echo 'after: ' . var_export(UrlPreview::isUrlCached($url), true) . PHP_EOL;
	echo 'empty: ' . var_export(UrlPreview::isUrlCached(''), true) . PHP_EOL;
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
before: false
after: true
empty: false
deleted: 33
```

## Смотрите также

- [getMetadataByUrl](get-metadata-by-url.md)
- [isEnabled](is-enabled.md)
