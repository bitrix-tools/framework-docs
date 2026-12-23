---
title: Проверить, что пул не учел запросов на изменение данных ConnectionPool::isSlavePossible
description: Метод ConnectionPool::isSlavePossible возвращает true, пока пул соединений не учел ни одного запроса на изменение данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::isSlavePossible` возвращает `true`, пока пул не учел ни одного запроса на изменение данных. Метод не проверяет, есть ли на сайте подчиненный сервер (slave). Чтобы узнать, куда пойдет запрос, вызовите [getSlaveConnection](get-slave-connection.md).

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function isSlavePossible()
```

## Возвращаемое значение

| Значение | Когда возвращает |
| --- | --- |
| `true` | Модуль Веб-кластер `cluster` не установлен или пул еще не учел запрос, который начинается не с `SELECT` или `SHOW` либо содержит `GET_LOCK` |
| `false` | Пул уже учел такой запрос. Значение не меняется до конца запроса к сайту |

## Особенности

- Значение `false` не означает, что все чтение идет на основной сервер (master). Пул отправляет туда чтение только измененных таблиц. Запросы к остальным таблицам могут уйти на подчиненный сервер.
- Пул учитывает и запросы без таблиц, например начало транзакции. После такого запроса метод возвращает `false`, хотя чтение по-прежнему может идти на подчиненный сервер.
- Запросы в режимах [ignoreDml](ignore-dml.md) и [useMasterOnly](use-master-only.md) не меняют значение.

## Примеры

**Пример.** Код проверяет состояние пула приложения:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = Application::getInstance()->getConnectionPool();

var_dump($pool->isSlavePossible());
```

Если модуль `cluster` не установлен, код выведет `bool(true)`.

## Смотрите также

- [ConnectionPool::getSlaveConnection](get-slave-connection.md)
- [ConnectionPool::isMasterOnly](is-master-only.md)
- [Основной и подчиненные серверы](index.md#master-slave)
