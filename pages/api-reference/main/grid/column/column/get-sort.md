---
title: Получить поле сортировки Column::getSort
description: Метод Grid\Column\Column::getSort возвращает поле сортировки колонки грида или null, если сортировать по колонке нельзя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::getSort` возвращает поле, по которому грид сортирует строки при нажатии на заголовок колонки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function getSort(): ?string
```

## Возвращаемое значение

Метод возвращает строку, которую передали в метод [setSort](set-sort.md) или в ключ `sort` конструктора. Если поле не задали, метод возвращает `null`.

Если метод возвращает `null`, компонент `main.ui.grid` не строит для колонки ссылку сортировки.

## Примеры

**Пример.** Код выводит колонки, по которым можно сортировать:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$columns = [
    new Column('ID', ['sort' => 'ID']),
    new Column('OWNER', ['sort' => 'OWNER_NAME']),
    new Column('NOTE'),
];

foreach ($columns as $column)
{
    $sort = $column->getSort();
    if ($sort !== null)
    {
        echo $column->getId() . ' -> ' . $sort . PHP_EOL;
    }
}
```

Код выведет:

```text
ID -> ID
OWNER -> OWNER_NAME
```

## Смотрите также

- [Column::setSort](set-sort.md)
