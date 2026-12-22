---
title: Задать идентификатор узла SqlTrackerQuery::setNode
description: Метод SqlTrackerQuery::setNode задает идентификатор узла соединения, приводит его к строке и возвращает тот же объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::setNode` задает идентификатор узла соединения, на котором выполнен запрос. Метод [Connection::query](../../db/connection/query.md) вызывает его сразу после создания объекта и передает результат метода [Connection::getNodeId](../../db/connection/get-node-id.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function setNode($node)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node\* | `string` | Задает идентификатор узла. Метод приводит значение к строке |

Сигнатура PHP не объявляет тип `node`.

## Возвращаемое значение

Метод возвращает тот же объект `SqlTrackerQuery`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает числовой идентификатор узла и выводит его:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query =
    (new SqlTracker())
        ->getNewTrackerQuery()
        ->setSql('SELECT 1')
        ->setNode(2)
;

var_dump($query->getNode());
```

Код выведет `string(1) "2"`.

Метод сохранил число `2` как строку.

## Смотрите также

- [SqlTrackerQuery::getNode](get-node.md)
