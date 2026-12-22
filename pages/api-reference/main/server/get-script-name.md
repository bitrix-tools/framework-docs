---
title: Получить значение SCRIPT_NAME Server::getScriptName
description: Метод Server::getScriptName возвращает путь к выполняемому скрипту от корня сайта — значение SCRIPT_NAME из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getScriptName` возвращает путь к выполняемому скрипту от корня сайта — значение `SCRIPT_NAME` из данных сервера. Метод [Request::getScriptName](../request/get-script-name.md) читает значение через этот метод.

Аналог в классическом API — элемент массива `$_SERVER['SCRIPT_NAME']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getScriptName()
```

## Возвращаемое значение

Метод возвращает строку из `SCRIPT_NAME`. Если ключа нет, метод возвращает `null`.

Если страницу открыл обработчик адресов `/bitrix/urlrewrite.php`, ключ `SCRIPT_NAME` содержит путь к обработчику. Метод [HttpRequest::getScriptFile](../http-request/get-script-file.md) возвращает путь к странице, которую подключил обработчик.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `SCRIPT_NAME` и пустой объект, затем выводит значение `SCRIPT_NAME` из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['SCRIPT_NAME' => '/index.php']);
$emptyServer = new Server([]);

var_dump($server->getScriptName(), $emptyServer->getScriptName());
```

Код выведет:

```text
string(10) "/index.php"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [Request::getScriptName](../request/get-script-name.md)
- [HttpRequest::getScriptFile](../http-request/get-script-file.md)
- [Server::transferUri](transfer-uri.md)
- [Context::getServer](../context/get-server.md)
