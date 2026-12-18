---
title: Проверить доступ к внутренней странице UrlPreview::checkDynamicPreviewAccess
description: Метод UrlPreview::checkDynamicPreviewAccess проверяет, что у пользователя есть доступ на чтение к внутренней странице по адресу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::checkDynamicPreviewAccess` проверяет доступ пользователя к внутренней странице. Обработчик страницы метод находит через [Router::dispatch](../router/dispatch.md) и вызывает его метод `checkUserReadAccess`.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function checkDynamicPreviewAccess($url, $userId = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес внутренней страницы |
| userId | `int` | Идентификатор пользователя. Значение `0` означает текущего пользователя |

## Возвращаемое значение

`true`, если обработчик найден, пользователь определен и `checkUserReadAccess` вернул `true`. `false` в остальных случаях.

## Особенности

Без метода `checkUserReadAccess` у класса обработчика метод всегда возвращает `false`.

При нулевом пользователе метод возвращает `false` даже при доступной странице. Поэтому в фоновой задаче без авторизации проверка доступа закрыта.

Метод не строит разметку и не читает запись метаданных.

## Примеры

**Пример.** Код проверяет доступ пользователя с идентификатором `1` к внутренней странице и только после этого строит предпросмотр без повторной проверки:

```php
<?php
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = '/vote-result/abc123';
$userId = 1;

if (UrlPreview::checkDynamicPreviewAccess($url, $userId))
{
	$html = UrlPreview::getDynamicPreview($url, false, $userId);
	echo $html === false ? 'Предпросмотр недоступен' : $html;
}
else
{
	echo 'Нет доступа к странице';
}
```

## Смотрите также

- [getDynamicPreview](get-dynamic-preview.md)
- [Router::dispatch](../router/dispatch.md)
