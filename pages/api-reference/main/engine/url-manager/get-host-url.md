---
title: Получить схему и хост сайта UrlManager::getHostUrl
description: Метод UrlManager::getHostUrl возвращает схему, хост и порт сайта без завершающей косой черты.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::getHostUrl` возвращает начало абсолютного адреса — схему, хост и порт, например `https://example.com`. Методы `create*` и [getEndPoint](get-end-point.md) вызывают его, если аргумент `absolute` равен `true`.

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public function getHostUrl(): string
```

## Возвращаемое значение

Метод возвращает строку без завершающей косой черты. Метод берет части строки из текущего запроса и настроек:

| Часть | Источник |
| --- | --- |
| Схема | `https`, если запрос пришел по HTTPS, иначе `http` |
| Хост | Константа `SITE_SERVER_NAME`, если она определена и не пустая. Иначе параметр `server_name` модуля `main`. Если и он пуст, хост из запроса |
| Порт | Порт сервера из запроса. Метод не добавляет порт `80` и `443` при любой схеме |

## Примеры

**Пример.** Код временно задает параметр `server_name` и выводит схему и хост. В блоке `finally` код возвращает прежнее значение параметра:

```php
<?php
use Bitrix\Main\Config\Option;
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$serverName = Option::get('main', 'server_name');
Option::set('main', 'server_name', 'example.com');

try
{
    echo UrlManager::getInstance()->getHostUrl();
}
finally
{
    Option::set('main', 'server_name', $serverName);
}
```

Код выведет `http://example.com`, если константа `SITE_SERVER_NAME` пуста и запрос пришел по HTTP на порт `80` или без порта, как при запуске из консоли.

## Смотрите также

- [UrlManager::getEndPoint](get-end-point.md)
- [UrlManager::create](create.md)
