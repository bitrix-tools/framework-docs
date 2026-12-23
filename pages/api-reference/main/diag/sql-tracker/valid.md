---
title: Проверить текущий запрос SqlTracker::valid
description: Метод SqlTracker::valid проверяет, указывает ли итератор на существующий запрос. Возвращает false, когда запросы кончились.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::valid` проверяет, есть ли запрос на текущей позиции итератора. Это часть интерфейса `\Iterator`. Проверка опирается на [key](key.md) и сравнивает его с `null`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function valid(): bool
```

## Возвращаемое значение

Метод возвращает `true`, пока указатель стоит на запросе, и `false`, когда указатель вышел за пределы списка.

## Примеры

**Пример.** Код проверяет `valid` у нового трекера и после одного запроса:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Diag\SqlTracker;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new SqlTracker();
$empty->rewind();
var_dump($empty->valid());

$connection = Application::getConnection();
$tracker = $connection->startTracker(true);

try
{
    $connection->queryScalar('SELECT COUNT(*) FROM ' . UserTable::getTableName());
}
finally
{
    $connection->stopTracker();
}

$tracker->rewind();
var_dump($tracker->valid());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [SqlTracker::key](key.md)
- [SqlTracker::current](current.md)
- [SqlTracker::next](next.md)
