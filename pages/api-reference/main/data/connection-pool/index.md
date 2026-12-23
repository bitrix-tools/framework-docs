---
title: ConnectionPool — пул соединений
description: 'Класс Bitrix\Main\Data\ConnectionPool создает именованные соединения по настройкам, хранит их до конца запроса к сайту и выбирает, на какой сервер отправить SQL-запрос — основной или подчиненный.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ConnectionPool` создает соединения с базами данных и NoSQL-хранилищами и хранит их под именами. Метод [Application::getConnectionPool](../../application/get-connection-pool.md) возвращает объект пула приложения.

Чтобы получить соединение, вызывайте метод [Application::getConnection](../../application/get-connection.md) — он сам обращается к пулу. Методы пула нужны в трех случаях:

- задать настройки соединения в коде, а не в файле `.settings.php`,
- открыть второе соединение с той же базой данных,
- направить чтение на основной сервер, если на сайте настроена репликация.

## Методы класса {#methods}

Методы класса делятся на две группы.

### Соединения

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает отдельный пул соединений | |
| [getConnection](get-connection.md) | Возвращает соединение по имени и создает его, если нужно | |
| [setConnectionParameters](set-connection-parameters.md) | Задает настройки соединения до конца запроса к сайту | |
| [cloneConnection](clone-connection.md) | Создает соединение с настройками другого соединения | |
| [disconnect](disconnect.md) | Закрывает подключения к базам данных | |

### Основной и подчиненные серверы

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSlaveConnection](get-slave-connection.md) | Возвращает соединение с подчиненным сервером или `null`, если запрос нужно выполнить на основном | |
| [useMasterOnly](use-master-only.md) | Включает и завершает режим, в котором все запросы идут на основной сервер | |
| [isMasterOnly](is-master-only.md) | Проверяет, включен ли режим основного сервера | |
| [ignoreDml](ignore-dml.md) | Включает и завершает режим, в котором пул не учитывает запросы на изменение данных | |
| [isSlavePossible](is-slave-possible.md) | Проверяет, что пул еще не учел ни одного запроса на изменение данных | |

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `DEFAULT_CONNECTION_NAME` | `default` | Имя соединения с основной базой данных сайта |

## Именованные соединения {#named-connections}

Имя соединения — ключ в секции `connections` файла `.settings.php` или строка, которую код передал в [setConnectionParameters](set-connection-parameters.md) или [cloneConnection](clone-connection.md). Если имя не указано, пул использует соединение `default`.

Пул создает соединение при первом обращении к имени:

1. Берет настройки, которые задал метод `setConnectionParameters`. Если их нет, читает секцию `connections`.
2. Подключает модуль из ключа `module`, если такой ключ есть.
3. Создает объект класса из ключа `className` и передает ему настройки. Пул добавляет к настройкам ключ `name` с именем соединения.

Для соединения `default` пул добавляет ключ `include_after_connected`, если его нет в настройках. Значение ключа — путь к файлу `php_interface/after_connect_d7.php` или `false`, если файла нет. Соединение с базой данных выполняет этот файл после подключения к серверу.

Пул не открывает подключение к серверу. Объект соединения сам подключается при первом запросе.

Формат настроек и пример дополнительного соединения — в статье [Конфигурация](../../../../database/configuration.md).

## Основной и подчиненные серверы {#master-slave}

При репликации основной сервер (master) принимает изменения, а подчиненные серверы (slave) получают их копию. Пул распределяет SQL-запросы, если установлен модуль Веб-кластер `cluster`. Без модуля все запросы идут на основной сервер.

Метод [DB\Connection::query](../../db/connection/query.md) перед каждым запросом передает его текст в метод [getSlaveConnection](get-slave-connection.md). Пул выбирает сервер по таблице:

| Условие | Сервер |
| --- | --- |
| Включен режим [useMasterOnly](use-master-only.md) | Основной |
| Запрос начинается не с `SELECT` или `SHOW` | Основной |
| Запрос содержит `GET_LOCK` | Основной |
| Запрос читает таблицу, которую код уже изменил во время этого запроса к сайту | Основной |
| Остальные запросы `SELECT` и `SHOW` | Подчиненный, если модуль `cluster` выбрал такой сервер, иначе основной |

Пул выбирает подчиненный сервер один раз за запрос к сайту. Если модуль `cluster` не нашел подходящего сервера или выбрал основной, пул не повторяет выбор до конца запроса.

### Что переводит чтение на основной сервер {#stop-slave}

После запроса на изменение данных пул запоминает имена таблиц из этого запроса. Дальше пул отправляет на основной сервер чтение только этих таблиц. Чтение остальных таблиц по-прежнему может уйти на подчиненный сервер. Пул хранит список таблиц до конца запроса к сайту и не передает его следующему запросу.

Пул запоминает и распознает таблицы не всегда:

- В режимах [useMasterOnly](use-master-only.md) и [ignoreDml](ignore-dml.md) пул не запоминает таблицы.
- Пул сравнивает имена с учетом регистра, поэтому пишите имя таблицы одинаково во всех запросах.
- Пул не распознает имена таблиц в двойных кавычках. В PostgreSQL метод [SqlHelper::quote](../../db/sql-helper/quote.md) заключает имена в такие кавычки, поэтому после записи читайте данные в режиме `useMasterOnly`.

{% note warning "" %}

Запрос `SELECT` через любое именованное соединение тоже может уйти на подчиненный сервер основной базы данных. Метод `query` не проверяет, к какой базе относится соединение. Если на сайте есть подчиненные серверы, выполняйте запросы к другой базе данных в режиме [useMasterOnly](use-master-only.md). В этом режиме запрос выполняет то соединение, у которого вызвали метод.

{% endnote %}

Как подключить подчиненный сервер, описано в статье [Репликация и кластеризация](../../../../performance/replication-and-clustering.md).

## Примеры {#examples}

**Пример.** Код задает настройки соединения `demo_api_memory` без файла `.settings.php`. Класс `DemoMemoryConnection` хранит значения в массиве, поэтому сервер не нужен. Код получает соединение по имени, записывает значение и читает его:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\NosqlConnection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryConnection extends NosqlConnection
{
    protected function connectInternal()
    {
        $this->resource ??= new ArrayObject();
        $this->isConnected = true;
    }

    protected function disconnectInternal()
    {
        $this->resource = null;
        $this->isConnected = false;
    }

    public function get($key)
    {
        return $this->getResource()[$key] ?? false;
    }

    public function set($key, $value)
    {
        $this->getResource()[$key] = $value;

        return true;
    }
}

Application::getInstance()
    ->getConnectionPool()
    ->setConnectionParameters('demo_api_memory', ['className' => DemoMemoryConnection::class])
;

Application::getConnection('demo_api_memory')->set('unit', 'kg');

echo Application::getConnection('demo_api_memory')->get('unit');
```

Код выведет `kg`.

Оба вызова `getConnection` вернули один объект, поэтому метод `get` прочитал значение, которое записал метод `set`.

## Смотрите также

- [Application::getConnectionPool](../../application/get-connection-pool.md)
- [Application::getConnection](../../application/get-connection.md)
- [Connection](../connection/index.md)
- [NosqlConnection](../nosql-connection/index.md)
- [Репликация и кластеризация](../../../../performance/replication-and-clustering.md)
