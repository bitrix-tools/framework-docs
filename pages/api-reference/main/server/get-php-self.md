---
title: Получить значение PHP_SELF Server::getPhpSelf
description: Метод Server::getPhpSelf возвращает путь к скрипту — значение PHP_SELF из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getPhpSelf` возвращает путь к скрипту — значение `PHP_SELF` из данных сервера. Путь может содержать часть адреса после имени файла, например `/index.php/catalog`. Метод [Request::getPhpSelf](../request/get-php-self.md) читает значение через этот метод.

Аналог в классическом API — элемент массива `$_SERVER['PHP_SELF']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getPhpSelf()
```

## Возвращаемое значение

Метод возвращает строку из `PHP_SELF`. Если ключа нет, метод возвращает `null`.

## Примеры

**Пример.** Код создает объект сервера с подставным значением `PHP_SELF` и пустой объект, затем выводит значение `PHP_SELF` из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['PHP_SELF' => '/index.php/catalog']);
$emptyServer = new Server([]);

var_dump($server->getPhpSelf(), $emptyServer->getPhpSelf());
```

Код выведет:

```text
string(18) "/index.php/catalog"
NULL
```

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса.

## Смотрите также

- [Request::getPhpSelf](../request/get-php-self.md)
- [Server::getScriptName](get-script-name.md)
- [Context::getServer](../context/get-server.md)
