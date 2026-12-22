---
title: Задать момент начала запроса SqlTrackerQuery::setQueryStartTime
description: Метод SqlTrackerQuery::setQueryStartTime задает момент начала запроса, приводит его к числу float и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setQueryStartTime` задает момент начала запроса. Классический API вызывает его, когда записывает в трассировщик запрос `$DB->Query`, и передает момент перед отправкой запроса в базу данных.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setQueryStartTime($time)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| time\* | `float` | Задает момент начала — метку времени Unix в секундах с долями секунды, например результат `microtime(true)`. Метод приводит значение к числу `float` |

Сигнатура PHP не объявляет тип `time`.

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Особенности

- Метод не меняет время запроса и общее время трассировщика. Время задают методы [setTime](set-time.md) и [addTime](add-time.md).
- Метод не влияет на замер времени. Методы [refinishQuery](refinish-query.md) и [finishQuery](finish-query.md) отсчитывают время от вызова метода [startQuery](start-query.md) или [restartQuery](restart-query.md).
- При вызове метод [startQuery](start-query.md) заменяет заданный момент текущим.

## Примеры

**Пример.** Код записывает в трассировщик момент начала, время и текст своего запроса, затем выводит момент начала:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();

$query =
    $tracker
        ->getNewTrackerQuery()
        ->setSql('SELECT 1')
        ->setTime(0.05)
        ->setQueryStartTime('1767225600.25')
;

var_dump($query->getQueryStartTime());
```

Код выведет `float(1767225600.25)`.

Метод сохранил строку `'1767225600.25'` как число `float`.

## Смотрите также

- [SqlTrackerQuery::getQueryStartTime](get-query-start-time.md)
- [SqlTrackerQuery::setTime](set-time.md)
