---
title: Прибавить время запроса SqlTracker::addTime
description: Метод SqlTracker::addTime прибавляет время запроса к общему времени трекера. Счетчик запросов и список запросов он не меняет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::addTime` прибавляет время запроса к общему времени трекера.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function addTime($time)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| time\* | `float` | Задает время запроса в секундах |

Сигнатура PHP не объявляет тип `time`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Счетчик запросов и список запросов метод не меняет: за них отвечает [getNewTrackerQuery](get-new-tracker-query.md).
- Метод вызывается из объекта запроса, когда тот завершает измерение. Прикладному коду он обычно не нужен.

## Примеры

**Пример.** Код прибавляет два значения времени и печатает сумму и счетчик:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$tracker->addTime(0.5);
$tracker->addTime(0.25);

echo $tracker->getTime() . PHP_EOL;
echo $tracker->getCounter();
```

Код выведет `0.75` и `0`.

## Смотрите также

- [SqlTracker::getTime](get-time.md)
- [SqlTracker::getNewTrackerQuery](get-new-tracker-query.md)
