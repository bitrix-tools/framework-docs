---
title: Получить данные богатой ссылки UrlPreview::getImRich
description: Метод UrlPreview::getImRich возвращает данные богатой ссылки для сообщения по внутренней ссылке через метод getImRich класса обработчика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getImRich` возвращает данные богатой ссылки для сообщения. Работу выполняет метод `getImRich` класса обработчика из [Router](../router/index.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getImRich($url, $checkAccess = true, $userId = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Адрес внутренней страницы |
| checkAccess | `bool` | Проверять доступ пользователя к странице. По умолчанию — `true` |
| userId | `int` | Идентификатор пользователя для проверки доступа. Значение `0` означает текущего пользователя |

## Возвращаемое значение

Объект `\Bitrix\Im\V2\Entity\Url\RichData` или `false`, если обработчик не найден, доступ запрещен или обработчик не реализует метод `getImRich`.

## Особенности

Методы [getImAttach](get-im-attach.md) и [getImRich](get-im-rich.md) вызывают один защищенный метод `getUrlInfoFromExternal`. Через него оба метода находят обработчик адреса и проверяют доступ пользователя, поэтому правила поиска обработчика и проверки доступа у них совпадают. Затем `getUrlInfoFromExternal` вызывает у класса обработчика одноименный метод — `getImAttach` или `getImRich`, если такой метод у класса есть.

Объект богатой ссылки строит обработчик адреса. Если у класса обработчика нет метода `getImRich`, метод возвращает `false`.

В параметры обработчика метод добавляет ключ `URL` с исходным адресом.

## Примеры

**Пример.** Код подключает модуль `im` и запрашивает данные богатой ссылки для внутреннего адреса. Если обработчик адреса не вернул данные, код выводит сообщение:

```php
<?php
use Bitrix\Im\V2\Entity\Url\RichData;
use Bitrix\Main\Loader;
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = '/vote-result/abc123';

if (Loader::includeModule('im'))
{
	$rich = UrlPreview::getImRich($url);
	if ($rich instanceof RichData)
	{
		echo 'Данные богатой ссылки получены';
	}
	else
	{
		echo 'Для адреса нет данных богатой ссылки';
	}
}
```

## Смотрите также

- [getImAttach](get-im-attach.md)
- [checkDynamicPreviewAccess](check-dynamic-preview-access.md)
