---
title: Получить вложение для сообщения UrlPreview::getImAttach
description: Метод UrlPreview::getImAttach возвращает вложение для сообщения по внутренней ссылке через метод getImAttach класса обработчика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getImAttach` возвращает вложение для сообщения по внутренней ссылке. Работу выполняет метод `getImAttach` класса обработчика из [Router](../router/index.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getImAttach($url, $checkAccess = true, $userId = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес внутренней страницы |
| checkAccess | `bool` | Проверять доступ пользователя к странице. По умолчанию — `true` |
| userId | `int` | Идентификатор пользователя для проверки доступа. Значение `0` означает текущего пользователя |

## Возвращаемое значение

Объект `\CIMMessageParamAttach` или `false`, если обработчик не найден, доступ запрещен или обработчик не реализует метод `getImAttach`.

## Особенности

Методы [getImAttach](get-im-attach.md) и [getImRich](get-im-rich.md) вызывают один защищенный метод `getUrlInfoFromExternal`. Через него оба метода находят обработчик адреса и проверяют доступ пользователя, поэтому правила поиска обработчика и проверки доступа у них совпадают. Затем `getUrlInfoFromExternal` вызывает у класса обработчика одноименный метод — `getImAttach` или `getImRich`, если такой метод у класса есть.

В параметры обработчика метод добавляет ключ `URL` с исходным адресом.

## Примеры

**Пример.** Код подключает модуль `im` и запрашивает вложение для внутреннего адреса. Если обработчик адреса не построил вложение, код выводит сообщение:

```php
<?php
use Bitrix\Main\Loader;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = '/vote-result/abc123';

if (Loader::includeModule('im'))
{
	$attach = UrlPreview::getImAttach($url);
	if ($attach instanceof \CIMMessageParamAttach)
	{
		echo 'Вложение для адреса построено';
	}
	else
	{
		echo 'Для адреса нет вложения';
	}
}
```

## Смотрите также

- [getImRich](get-im-rich.md)
- [getDynamicPreview](get-dynamic-preview.md)
