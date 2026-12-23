---
title: Создать объект запроса SqlTracker::getNewTrackerQuery
description: Метод SqlTracker::getNewTrackerQuery создает объект SqlTrackerQuery, добавляет его в список и увеличивает счетчик запросов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::getNewTrackerQuery` создает объект запроса, добавляет его в список и увеличивает счетчик.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function getNewTrackerQuery()
```

## Возвращаемое значение

Метод возвращает новый объект [`Bitrix\Main\Diag\SqlTrackerQuery`](../sql-tracker-query/index.md), связанный с этим трекером. Через этот объект трекер получает время запроса методом [addTime](add-time.md).

## Особенности

- Каждый вызов добавляет в список еще один объект и увеличивает счетчик на единицу.
- Метод вызывается из кода соединения при выполнении запроса. Прикладному коду он обычно не нужен.
- Объект создается пустым: текст запроса и время появляются, когда соединение передаст их объекту.

## Примеры

**Пример.** Код создает объект запроса вручную и печатает счетчик:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tracker = new SqlTracker();
$query = $tracker->getNewTrackerQuery();

echo get_class($query) . PHP_EOL;
echo $tracker->getCounter();
```

Код выведет `Bitrix\Main\Diag\SqlTrackerQuery` и `1`.

## Смотрите также

- [SqlTracker::getQueries](get-queries.md)
- [SqlTracker::addTime](add-time.md)
- [SqlTracker::getCounter](get-counter.md)
