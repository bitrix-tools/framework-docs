---
title: Показать форму правки UrlPreview::showEdit
description: Метод UrlPreview::showEdit выводит HTML-код формы правки значения пользовательского поля типа url_preview.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::showEdit` выводит HTML-код формы правки значения пользовательского поля. Метод вызывается как обработчик показа поля типа `url_preview` в форме редактирования.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function showEdit($userField, $userFieldParams)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Значение пользовательского поля с идентификатором записи метаданных в ключе `VALUE` |
| userFieldParams\* | `array` | Параметры пользовательского поля |

## Возвращаемое значение

HTML-код формы правки или `null`, когда метод не может показать предпросмотр.

## Особенности

Метод вызывает [showView](show-view.md) с признаком правки. Поэтому тег кеша метод не возвращает, значение остается внутренним.

В режиме правки запись метаданных может быть пустой, тогда форма показывает пустое значение.

## Примеры

**Пример.** Код вызывает метод для значения поля с сохраненной записью метаданных и выводит начало формы:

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

	$edit = UrlPreview::showEdit(['VALUE' => [$id]], []);
	$flatEdit = str_replace(["\r\n", "\r", "\n", "\t"], ' ', (string)$edit);

	echo 'id: ' . var_export($id, true) . PHP_EOL;
	echo 'edit: ' . var_export(mb_substr($flatEdit, 0, 120), true) . PHP_EOL;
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
id: 39
edit: ' <div  class="urlpreview urlpreview__edit"   id=""  data-field-id=""  >  <input type="hidden" class="urlpreview__ufvalue'
deleted: 39
```

В скрытое поле формы метод записывает подписанное значение `ид записи.подпись`: идентификатор подписан методом [sign](sign.md).

## Смотрите также

- [showView](show-view.md)
- [setMetadataImage](set-metadata-image.md)
