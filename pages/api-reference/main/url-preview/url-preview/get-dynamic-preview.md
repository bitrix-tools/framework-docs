---
title: Построить предпросмотр внутренней страницы UrlPreview::getDynamicPreview
description: Метод UrlPreview::getDynamicPreview находит обработчик внутренней страницы через Router, проверяет доступ пользователя и возвращает HTML-код предпросмотра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getDynamicPreview` строит HTML-код предпросмотра для внутренней страницы сайта. Обработчик страницы метод находит через [Router::dispatch](../router/dispatch.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getDynamicPreview($url, $checkAccess = true, $userId = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес внутренней страницы |
| checkAccess | `bool` | Проверять доступ пользователя к странице. По умолчанию — `true` |
| userId | `int` | Идентификатор пользователя для проверки доступа. Значение `0` означает текущего пользователя |

## Возвращаемое значение

HTML-код предпросмотра или `false`. Метод возвращает `false`, если обработчик не найден, модуль обработчика не подключился, доступ запрещен или обработчик вернул пустую строку.

## Особенности

Перед поиском обработчика метод разворачивает короткую ссылку, если адрес является короткой ссылкой сайта.

Проверка доступа выполняется только при `$checkAccess = true`. Без метода `checkUserReadAccess` у класса обработчика метод возвращает `false`, а при нулевом пользователе проверка доступа закрывает предпросмотр.

Метод не сохраняет запись метаданных. Он строит разметку по текущему состоянию страницы.

## Примеры

**Пример.** Код запрашивает предпросмотр внутренней страницы для текущего пользователя. Если у адреса нет обработчика, у пользователя нет доступа или обработчик не построил разметку, код выводит сообщение:

```php
<?php
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = '/vote-result/abc123';

$html = UrlPreview::getDynamicPreview($url);
if ($html === false)
{
	echo 'Предпросмотр недоступен';
}
else
{
	echo $html;
}
```

## Смотрите также

- [checkDynamicPreviewAccess](check-dynamic-preview-access.md)
- [Router::dispatch](../router/dispatch.md)
