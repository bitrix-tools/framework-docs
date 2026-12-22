---
title: Задать параметр binds SqlTrackerQuery::setBinds
description: Метод SqlTrackerQuery::setBinds задает массив binds запроса и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setBinds` задает массив `binds` запроса. Метод только сохраняет массив в сведениях о запросе и не влияет на выполнение запроса.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setBinds(array $binds)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| binds\* | `array` | Задает массив `binds` запроса |

Сигнатура объявляет тип `array`, поэтому для `null` PHP выбрасывает `TypeError`. Только метод [startQuery](start-query.md) без второго аргумента сбрасывает массив в `null`. При этом метод заменяет текст запроса и начинает новый замер времени.

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает текст запроса и массив `binds` и выводит массив:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query =
    (new SqlTracker())
        ->getNewTrackerQuery()
        ->setSql('SELECT 1')
        ->setBinds(['CODE' => 'kg'])
;

echo json_encode($query->getBinds());
```

Код выведет `{"CODE":"kg"}`.

## Смотрите также

- [SqlTrackerQuery::getBinds](get-binds.md)
- [SqlTrackerQuery::setSql](set-sql.md)
