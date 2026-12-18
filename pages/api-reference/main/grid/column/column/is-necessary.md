---
title: Проверить, нужны ли поля колонки в запросе всегда Column::isNecessary
description: Метод Grid\Column\Column::isNecessary проверяет, нужны ли поля колонки грида в запросе, даже если колонка скрыта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::isNecessary` проверяет, нужны ли поля колонки в запросе всегда, даже если колонка скрыта.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function isNecessary(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если признак задали методом [setNecessary](set-necessary.md) или ключом `necessary` конструктора. Иначе метод возвращает `false`.

Метод [Columns::getSelect](../columns/get-select.md) вызывает `isNecessary` у каждой колонки, когда получает список идентификаторов колонок.

## Примеры

**Пример.** Код выводит колонки, поля которых нужны в запросе всегда:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$columns = [
    new Column('ID', ['necessary' => true]),
    new Column('TITLE'),
    new Column('ACTIVE', ['necessary' => true]),
];

foreach ($columns as $column)
{
    if ($column->isNecessary())
    {
        echo $column->getId() . PHP_EOL;
    }
}
```

Код выведет:

```text
ID
ACTIVE
```

## Смотрите также

- [Column::setNecessary](set-necessary.md)
- [Columns::getSelect](../columns/get-select.md)
