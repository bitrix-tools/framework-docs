---
title: Направить запросы на основной сервер ConnectionPool::useMasterOnly
description: Метод ConnectionPool::useMasterOnly включает и завершает режим, в котором все SQL-запросы идут на основной сервер, даже если на сайте есть подчиненные.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::useMasterOnly` включает и завершает режим основного сервера (master). В этом режиме пул не отправляет запросы на подчиненные серверы (slave).

Режим нужен, если данные записал другой запрос к сайту и репликация могла еще не завершиться. Включайте режим и для запросов к другой базе данных через именованное соединение. Иначе запрос `SELECT` может уйти на подчиненный сервер основной базы данных.

Аналоги в классическом API — методы `CDatabase::StartUsingMasterOnly` и `CDatabase::StopUsingMasterOnly`. Они вызывают `useMasterOnly` у пула приложения.

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function useMasterOnly($mode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mode\* | `bool` | Задает действие. Значение `true` включает режим, значение `false` завершает его |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод ведет счетчик. Вызов с `true` увеличивает его на единицу, вызов с `false` — уменьшает. Режим включен, пока счетчик больше нуля, поэтому для каждого вызова с `true` нужен вызов с `false`.
- Не вызывайте метод с `false` без парного вызова с `true`. Счетчик станет отрицательным, и следующий вызов с `true` не включит режим.
- В этом режиме пул не запоминает измененные таблицы. После завершения режима чтение этих таблиц может снова уйти на подчиненный сервер, где новых данных еще нет. Читайте записанные данные до вызова с `false`.
- Вызывайте метод у пула приложения из [Application::getConnectionPool](../../application/get-connection-pool.md). Режим отдельного пула не влияет на запросы.

## Примеры

**Пример.** Код включает режим, считает пользователей на основном сервере и завершает режим в `finally`, чтобы исключение не оставило его включенным:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = Application::getInstance()->getConnectionPool();
$pool->useMasterOnly(true);

try
{
    $count = UserTable::getCount();
    var_dump($pool->isMasterOnly());
}
finally
{
    $pool->useMasterOnly(false);
}

var_dump($count > 0);
var_dump($pool->isMasterOnly());
```

Код выведет `bool(true)`, `bool(true)` и `bool(false)`.

## Смотрите также

- [ConnectionPool::isMasterOnly](is-master-only.md)
- [ConnectionPool::getSlaveConnection](get-slave-connection.md)
- [Как читать актуальные данные из master-базы](../../../../performance/replication-and-clustering.md#master-only)
