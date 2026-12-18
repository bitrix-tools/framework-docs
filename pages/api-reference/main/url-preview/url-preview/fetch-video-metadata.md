---
title: Загрузить метаданные видео UrlPreview::fetchVideoMetaData
description: Метод UrlPreview::fetchVideoMetaData загружает метаданные видео для доверенного хоста и собирает код встраиваемой рамки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::fetchVideoMetaData` загружает метаданные видео по адресу. Для доверенного хоста метод собирает код рамки, если провайдер вернул адрес проигрывателя без готовой рамки.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function fetchVideoMetaData($url)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес страницы с видео |

## Возвращаемое значение

Массив метаданных с ключом `EMBED` или `false`. Метод возвращает `false`, если хост не доверенный и предпросмотр выключен, загрузка не удалась или провайдер не дал ни рамки, ни признака видео.

## Особенности

Метод работает, когда хост доверенный или когда включена опция `url_preview_enable`.

Метод резервирует запись метаданных через [reserveIdForUrl](reserve-id-for-url.md) и записывает в нее результат загрузки. Запись остается в базе данных.

Если в `EMBED` нет тега `iframe`, метод собирает рамку с адресом из [getInnerFrameUrl](get-inner-frame-url.md). Размеры рамки метод берет из полей `VIDEO_WIDTH` и `VIDEO_HEIGHT`, а при нулевых значениях подставляет `IFRAME_MAX_WIDTH` и `IFRAME_MAX_HEIGHT`.

## Примеры

**Пример.** Код запрашивает метаданные видео с доверенного хоста и удаляет созданную запись:

```php
<?php
use Bitrix\Main\UrlPreview\UrlMetadataTable;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://rutube.ru/video/775092774f88bfa2caba96d3232ba05b/';
$metadata = false;
try
{
	$metadata = UrlPreview::fetchVideoMetaData($url);

	echo 'id: ' . var_export($metadata['ID'], true) . PHP_EOL;
	echo 'type: ' . var_export($metadata['TYPE'], true) . PHP_EOL;
	echo 'title: ' . var_export($metadata['TITLE'], true) . PHP_EOL;
	echo 'embed: ' . var_export(mb_substr((string)$metadata['EMBED'], 0, 80), true) . PHP_EOL;
	echo 'width: ' . var_export($metadata['EXTRA']['VIDEO_WIDTH'] ?? null, true) . PHP_EOL;
	echo 'height: ' . var_export($metadata['EXTRA']['VIDEO_HEIGHT'] ?? null, true) . PHP_EOL;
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
id: 72
type: 'S'
title: 'Новый интерфейс Битрикс24'
embed: '<iframe src="https://rutube.ru/play/embed/775092774f88bfa2caba96d3232ba05b" allo'
width: '640'
height: '340'
deleted: 72
```

Хост `rutube.ru` есть в списке доверенных, поэтому метод работает и при выключенной опции. Тег `iframe` провайдер возвращает сам, поэтому рамку через [getInnerFrameUrl](get-inner-frame-url.md) метод не собирает. Поля `VIDEO_WIDTH` и `VIDEO_HEIGHT` метод записывает в массив `EXTRA`.

## Смотрите также

- [isHostTrusted](is-host-trusted.md)
- [getInnerFrameUrl](get-inner-frame-url.md)
