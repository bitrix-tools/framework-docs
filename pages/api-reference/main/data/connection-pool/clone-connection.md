---
title: Создать копию соединения ConnectionPool::cloneConnection
description: Метод ConnectionPool::cloneConnection создает новое соединение с настройками существующего и сохраняет его в пуле под новым именем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::cloneConnection` создает новое соединение с настройками другого соединения и сохраняет его в пуле под новым именем. Метод копирует только настройки. Новый объект сам открывает подключение при первом запросе.

Второе соединение с той же базой данных нужно, если запросы должны выполняться отдельно от соединения по умолчанию. Например, так ядро создает отдельное соединение для хранения сессий в базе данных. В MySQL транзакция одного соединения не включает запросы другого.

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function cloneConnection($name, $newName, array $parameters = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя соединения, настройки которого нужно взять. Создавать это соединение заранее не нужно, достаточно настроек |
| newName\* | `string` | Задает имя нового соединения |
| parameters | `array` | Задает настройки, которые заменяют настройки исходного соединения или дополняют их. По умолчанию — пустой массив |

Сигнатура PHP объявляет тип только у параметра `parameters`. Остальные типы в таблице описывают назначение аргументов.

## Возвращаемое значение

Метод возвращает объект нового соединения. Ключ `className` из настроек задает класс объекта.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Код передал в параметр `name` пустую строку |
| `Bitrix\Main\Config\ConfigurationException` | Настроек соединения `name` нет или класс из ключа `className` не найден |
| `Bitrix\Main\LoaderException` | В ключе `module` пустая строка или недопустимое имя модуля |

## Особенности

- Каждый вызов создает новый объект. Если имя `newName` занято, новое соединение заменяет прежнее в пуле. Пул не вызывает метод `disconnect` у прежнего соединения. Чтобы не создавать соединение повторно, сначала проверьте результат [getConnection](get-connection.md).
- Пул не сохраняет настройки копии, поэтому ее имя нельзя передать в параметр `name` следующего вызова.
- В MySQL новое соединение открывает отдельную сессию сервера.
- В PostgreSQL копия с теми же адресом, базой данных, логином, паролем и кодировкой работает в той же сессии, что и исходное соединение. Класс `PgsqlConnection` вызывает функцию `pg_connect` без флага `PGSQL_CONNECT_FORCE_NEW`, и PHP возвращает уже открытое подключение. Не вызывайте у такой копии метод [disconnect](../connection/disconnect.md) — он закроет и подключение исходного соединения.
- Если на сайте есть подчиненные серверы (slave), запрос `SELECT` через новое соединение может уйти на один из них. Чтобы запрос выполнило именно новое соединение, включите режим [useMasterOnly](use-master-only.md).

## Примеры

**Пример.** Код создает второе соединение с базой данных сайта и выполняет через него запрос. Режим `useMasterOnly` гарантирует, что запрос выполнит именно это соединение. Затем код проверяет, что соединение хранится в пуле под новым именем и отличается от соединения по умолчанию:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\ConnectionPool;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = Application::getInstance()->getConnectionPool();
$connection = $pool->cloneConnection(ConnectionPool::DEFAULT_CONNECTION_NAME, 'demo_api_second');

$pool->useMasterOnly(true);

try
{
    echo $connection->queryScalar('SELECT 1') . "\n";
}
finally
{
    $pool->useMasterOnly(false);
}

var_dump($pool->getConnection('demo_api_second') === $connection);
var_dump($pool->getConnection() === $connection);
```

Код выведет:

```text
1
bool(true)
bool(false)
```

Закрывать подключение не нужно. Ядро закроет подключения пула приложения в конце запроса к сайту.

## Смотрите также

- [ConnectionPool::getConnection](get-connection.md)
- [ConnectionPool::setConnectionParameters](set-connection-parameters.md)
- [Connection::disconnect](../connection/disconnect.md)
