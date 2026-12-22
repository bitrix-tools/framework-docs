---
title: Получить размер выборки SqlTrackerQuery::getLength
description: Метод SqlTrackerQuery::getLength возвращает суммарный размер прочитанных строк результата в байтах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::getLength` возвращает суммарный размер строк, которые код прочитал из результата запроса. Размер растет при каждом чтении строки методами `fetch`, `fetchAll` и `fetchRaw` объекта [Result](../../db/result/index.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function getLength(): int
```

## Возвращаемое значение

Метод возвращает размер в байтах `int`. Если код не читал строки, метод возвращает `0`.

Метод [Result::getLength](../../db/result/get-length.md) возвращает размер одной строки. Для MySQL это сумма длин значений строки. Для PostgreSQL метод `Result::getLength` всегда возвращает `0`, поэтому размер выборки тоже остается равным `0`.

## Примеры

**Пример.** Код выполняет запрос, читает две строки и выводит размер выборки. Блок `finally` останавливает отслеживание:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTracker(true);

try
{
    $result = $connection->query("SELECT 'kg' AS CODE UNION SELECT 'g'");
    $result->fetchAll();
}
finally
{
    $connection->stopTracker();
}

echo $result->getTrackerQuery()->getLength();
```

Код выведет `3`.

Значение `kg` занимает два байта, значение `g` — один.

## Смотрите также

- [SqlTrackerQuery::addLength](add-length.md)
- [SqlTrackerQuery::getFetchedRowsCount](get-fetched-rows-count.md)
