---
title: Учесть прочитанную строку SqlTrackerQuery::incrementFetched
description: Метод SqlTrackerQuery::incrementFetched увеличивает на единицу число прочитанных строк результата запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTrackerQuery::incrementFetched` увеличивает на единицу число прочитанных строк результата. Метод [Result::fetchRaw](../../db/result/fetch-raw.md) вызывает его, когда читает строку. Если строк больше нет, метод `fetchRaw` не вызывает `incrementFetched`.

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTrackerQuery`:

```php
public function incrementFetched(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код трижды учитывает прочитанную строку и выводит число прочитанных строк:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = (new SqlTracker())->getNewTrackerQuery();

for ($i = 0; $i < 3; $i++)
{
    $query->incrementFetched();
}

echo $query->getFetchedRowsCount();
```

Код выведет `3`.

## Смотрите также

- [SqlTrackerQuery::getFetchedRowsCount](get-fetched-rows-count.md)
- [SqlTrackerQuery::addLength](add-length.md)
