---
title: Начать замер запроса SqlTrackerQuery::startQuery
description: Метод SqlTrackerQuery::startQuery запоминает текст запроса и параметр binds и начинает замер времени. Замер завершает метод finishQuery.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::startQuery` запоминает текст запроса и параметр `binds` и начинает замер времени. Замер завершает метод [finishQuery](finish-query.md). Реализация соединения, например `MysqliConnection`, вызывает `startQuery` перед отправкой запроса в базу данных, а `finishQuery` — после ответа.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function startQuery($sql, ?array $binds = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sql\* | `string` | Задает текст запроса |
| binds | `array`, `null` | Задает параметр `binds` запроса. По умолчанию — `null` |

Сигнатура PHP не объявляет тип `sql`. Метод сохраняет значение как есть, без приведения к строке.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- При вызове метод заменяет текст запроса и параметр `binds`, которые объект хранил раньше.
- Метод запоминает момент начала запроса. Метод [getQueryStartTime](get-query-start-time.md) возвращает этот момент. Метод [restartQuery](restart-query.md) начинает новый отсчет, но момент начала запроса не меняет.
- Метод не меняет время запроса. Время рассчитывает метод [finishQuery](finish-query.md).

## Примеры

**Пример.** Код замеряет участок, который ждет 0,1 секунды, как запрос в своем трассировщике:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$query = $tracker->getNewTrackerQuery();

$query->startQuery('SELECT 1', ['ID' => 1]);
usleep(100000);
$query->finishQuery();

echo $query->getSql() . ', binds: ' . count($query->getBinds()) . ', ' . round($query->getTime(), 1) . ' s';
```

Код выведет `SELECT 1, binds: 1, 0.1 s`.

Точное время немного больше 0,1 секунды и меняется от запуска к запуску, поэтому пример округляет его до одного знака.

## Смотрите также

- [SqlTrackerQuery::finishQuery](finish-query.md)
- [SqlTrackerQuery::restartQuery](restart-query.md)
