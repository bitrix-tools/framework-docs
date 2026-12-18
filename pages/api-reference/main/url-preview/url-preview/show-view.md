---
title: Показать предпросмотр UrlPreview::showView
description: Метод UrlPreview::showView выводит HTML-код предпросмотра для значения пользовательского поля типа url_preview.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::showView` выводит HTML-код предпросмотра для значения пользовательского поля. Метод вызывается как обработчик показа поля типа `url_preview`.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function showView($userField, $userFieldParams, &$cacheTag, $edit = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Значение пользовательского поля. Идентификатор записи метаданных метод берет из первого элемента ключа `VALUE` |
| userFieldParams\* | `array` | Параметры пользовательского поля, которые метод передает компоненту |
| cacheTag\* | `string` | Тег кеша предпросмотра. Метод принимает значение по ссылке и записывает в него тег |
| edit | `bool` | Строить предпросмотр для формы правки. По умолчанию — `false` |

## Возвращаемое значение

HTML-код предпросмотра или `null`, если предпросмотр выключен, записи нет или у пользователя нет доступа к внутренней странице.

## Особенности

В начале работы метод очищает тег кеша. Для внутренней страницы метод записывает в тег значение метода `getCacheTag` класса обработчика, если такой метод есть.

Запись типа `TYPE_TEMPORARY` метод дополняет метаданными через [resolveTemporaryMetadata](resolve-temporary-metadata.md).

Для записи типа `TYPE_DYNAMIC` метод находит обработчик через `Router::dispatch`. В режиме правки метод проверяет доступ обработчика методом `checkUserReadAccess`, а без такого метода возвращает `null`.

Разметку метод собирает компонентом `bitrix:main.urlpreview` и возвращает его вывод строкой.

## Примеры

**Пример.** Код вызывает метод для значения поля с сохраненной записью метаданных и выводит начало разметки и тег кеша:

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

	$cacheTag = 'start';
	$view = UrlPreview::showView(['VALUE' => [$id]], [], $cacheTag);
	$flatView = str_replace(["\r\n", "\r", "\n", "\t"], ' ', (string)$view);

	echo 'id: ' . var_export($id, true) . PHP_EOL;
	echo 'tag: ' . var_export($cacheTag, true) . PHP_EOL;
	echo 'view: ' . var_export(mb_substr($flatView, 0, 120), true) . PHP_EOL;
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
id: 38
tag: ''
view: ' <div class="urlpreview">    <div class="urlpreview__frame">        <div class="urlpreview__container ">            <div'
deleted: 38
```

Разметку метод возвращает строкой, тег кеша остался пустым: запись внешней страницы не связана с классом обработчика, поэтому метод не записывает тег.

## Смотрите также

- [showEdit](show-edit.md)
- [getMetadataAndHtmlByUrl](get-metadata-and-html-by-url.md)
- [Пользовательские поля](../../../../cms-basics/userfields.md)
