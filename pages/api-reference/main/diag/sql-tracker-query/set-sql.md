---
title: Задать текст запроса SqlTrackerQuery::setSql
description: Метод SqlTrackerQuery::setSql задает текст запроса, приводит его к строке и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setSql` задает текст запроса. Классический API вызывает его, когда записывает в трассировщик запрос `$DB->Query`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setSql($sql)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sql\* | `string` | Задает текст запроса. Метод приводит значение к строке |

Сигнатура PHP не объявляет тип `sql`.

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает текст запроса и время в одной цепочке и выводит текст:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query =
    (new SqlTracker())
        ->getNewTrackerQuery()
        ->setSql('SELECT 1')
        ->setTime(0.01)
;

echo $query->getSql();
```

Код выведет `SELECT 1`.

## Смотрите также

- [SqlTrackerQuery::getSql](get-sql.md)
- [SqlTrackerQuery::setTime](set-time.md)
