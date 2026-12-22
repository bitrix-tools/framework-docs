---
title: Проверить, подключено ли соединение Connection::isConnected
description: Метод Connection::isConnected возвращает признак подключения, который ведут методы наследника connectInternal и disconnectInternal.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Connection::isConnected` проверяет, подключено ли соединение. Метод не обращается к серверу, а возвращает значение свойства `$isConnected`.

Сигнатура метода в классе `Bitrix\Main\Data\Connection`:

```php
public function isConnected()
```

## Возвращаемое значение

Метод возвращает `true`, если соединение подключено, и `false`, если нет.

## Особенности

- Признак ведет наследник. Метод `connectInternal` присваивает ему `true`, а метод `disconnectInternal` — `false`. Метод [connect](connect.md) сбрасывает признак в `false` перед подключением.
- Метод не проверяет, жив ли сервер. Если сервер закрыл подключение сам, метод вернет `true`.
- Соединение с отложенным подключением возвращает `false`, пока код не выполнит первый запрос или не вызовет [getResource](get-resource.md).

## Примеры

**Пример.** Код создает в пуле соединение `demo_api_connection` с настройками соединения по умолчанию и проверяет признак до и после первого запроса:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection =
    Application::getInstance()
        ->getConnectionPool()
        ->cloneConnection('default', 'demo_api_connection')
;

try
{
    var_dump($connection->isConnected());

    $connection->queryScalar('SELECT 1');
    var_dump($connection->isConnected());
}
finally
{
    $connection->disconnect();
}
```

Код выведет `bool(false)` и `bool(true)`.

Пул только создал объект соединения. Первый запрос открыл подключение.

## Смотрите также

- [Connection::connect](connect.md)
- [Connection::disconnect](disconnect.md)
- [DB\Connection::isDeferred](../../db/connection/is-deferred.md)
