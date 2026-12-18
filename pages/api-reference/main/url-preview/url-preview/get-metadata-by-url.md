---
title: Получить метаданные по адресу UrlPreview::getMetadataByUrl
description: Метод UrlPreview::getMetadataByUrl возвращает метаданные адреса, при необходимости загружает их из внешней страницы и сохраняет в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getMetadataByUrl` возвращает метаданные адреса. Если записи нет и загрузка разрешена, метод получает метаданные внешней страницы и сохраняет их в [UrlMetadataTable](../url-metadata-table/index.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getMetadataByUrl($url, $addIfNew = true, $reuseExistingMetadata = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес страницы. Метод приводит адрес к нижнему регистру хоста и подставляет схему, если ее нет |
| addIfNew | `bool` | Загружать и сохранять метаданные, если записи нет. По умолчанию — `true` |
| reuseExistingMetadata | `bool` | Читать сохраненную запись. По умолчанию — `true`. Со значением `false` метод не читает базу данных и работает как загрузка новой записи |

## Возвращаемое значение

Массив записи метаданных или `false`. Массив содержит поля `ID`, `URL`, `TYPE`, `TITLE`, `DESCRIPTION`, `IMAGE_ID`, `IMAGE`, `EMBED`, `EXTRA`, `DATE_INSERT` и `DATE_EXPIRE`.

## Особенности

При выключенной опции `url_preview_enable` метод возвращает `false` и ничего не загружает.

Пустой после подготовки адрес метод тоже возвращает как `false`.

Сохраненную временную запись метод дополняет метаданными через [resolveTemporaryMetadata](resolve-temporary-metadata.md), если загрузка разрешена.

У сохраненной статической записи метод проверяет `DATE_EXPIRE`. Если дата прошла, метод обновляет метаданные и возвращает запись, когда обновление удалось. Если обновление не удалось, метод переходит к загрузке новой записи.

Когда записи нет, метод резервирует идентификатор через [reserveIdForUrl](reserve-id-for-url.md), загружает метаданные и записывает их в зарезервированную запись.

## Примеры

**Пример.** Код запрашивает метаданные внешней страницы, выводит поля записи и удаляет запись:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://www.bitrix24.ru/';
$metadata = false;
try
{
	$metadata = UrlPreview::getMetadataByUrl($url);

	echo 'enabled: ' . var_export(UrlPreview::isEnabled(), true) . PHP_EOL;
	echo 'id: ' . var_export($metadata['ID'], true) . PHP_EOL;
	echo 'type: ' . var_export($metadata['TYPE'], true) . PHP_EOL;
	echo 'title: ' . var_export($metadata['TITLE'], true) . PHP_EOL;
	echo 'image: ' . var_export($metadata['IMAGE'], true) . PHP_EOL;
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
enabled: true
id: '27'
type: 'S'
title: 'Битрикс24: 5 важных инструментов для бизнеса'
image: 'https://www.bitrix24.ru/images/content_ru/share/base-share.png'
deleted: '27'
```

Идентификатор записи в вашей системе будет другим: метод резервирует следующий свободный. Запись типа `S` — статическая, ее метод сохраняет при загрузке страницы.

## Смотрите также

- [getMetadataAndHtmlByUrl](get-metadata-and-html-by-url.md)
- [isUrlCached](is-url-cached.md)
- [reserveIdForUrl](reserve-id-for-url.md)
