---
title: Не учитывать запросы на изменение данных ConnectionPool::ignoreDml
description: Метод ConnectionPool::ignoreDml включает и завершает режим, в котором запись в таблицу не переводит следующее чтение этой таблицы на основной сервер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::ignoreDml` включает и завершает режим, в котором пул не учитывает запросы на изменение данных. Запись идет на основной сервер (master), но пул не запоминает измененные таблицы. Поэтому следующее чтение этих таблиц может уйти на подчиненный сервер (slave).

Режим подходит для служебной записи, которую код не читает во время того же запроса к сайту. Например, в этом режиме ядро пишет в журнал событий и обновляет дату последней активности пользователей. Если код читает таблицу после записи, не включайте режим — подчиненный сервер может вернуть старые данные.

Аналог в классическом API — ключ `ignore_dml` в параметре `$arOptions` метода `CDatabase::Query`.

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function ignoreDml($mode)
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
- Режим не отменяет то, что пул уже запомнил. Если таблицу изменили до включения режима, ее чтение по-прежнему идет на основной сервер.
- Вызывайте метод у пула приложения из [Application::getConnectionPool](../../application/get-connection-pool.md). Режим отдельного пула не влияет на запросы.

## Примеры

**Пример.** Код создает таблицу `demo_api_visit` и добавляет в нее запись в режиме `ignoreDml`. Затем код выводит число добавленных записей. Внутренний блок `finally` удаляет таблицу, внешний завершает режим:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$pool = Application::getInstance()->getConnectionPool();

$pool->ignoreDml(true);

try
{
    $connection->createTable('demo_api_visit', ['CODE' => new StringField('CODE')]);

    try
    {
        $connection->queryExecute("INSERT INTO demo_api_visit (CODE) VALUES ('kg')");
        echo $connection->getAffectedRowsCount();
    }
    finally
    {
        $connection->dropTable('demo_api_visit');
    }
}
finally
{
    $pool->ignoreDml(false);
}
```

Код выведет `1`.

## Смотрите также

- [ConnectionPool::isSlavePossible](is-slave-possible.md)
- [ConnectionPool::useMasterOnly](use-master-only.md)
- [Основной и подчиненные серверы](index.md#master-slave)
