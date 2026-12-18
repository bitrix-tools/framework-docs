---
title: Проверить, показывается ли колонка по умолчанию Column::isDefault
description: Метод Grid\Column\Column::isDefault проверяет, показывается ли колонка грида, пока пользователь не настроил набор колонок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::isDefault` проверяет, показывается ли колонка по умолчанию — пока пользователь не выбрал колонки в настройках грида.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function isDefault(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если колонку отметили методом [setDefault](set-default.md) или ключом `default` конструктора. Иначе метод возвращает `false`.

## Особенности

- Трейт `UI\ColumnFields` объявляет этот метод абстрактным, а класс `Column` реализует его. Метод трейта `isShown` возвращает результат `isDefault`, если видимость колонки не задали методом `setShown`.
- Метод [Grid::getVisibleColumnsIds](../../grid/get-visible-columns-ids.md) отбирает колонки по результату `isDefault`, если у пользователя нет настроек грида.

## Примеры

**Пример.** Код выводит идентификаторы колонок, которые грид покажет по умолчанию:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$columns = [
    new Column('ID', ['default' => true]),
    new Column('TITLE', ['default' => true]),
    new Column('CODE'),
];

foreach ($columns as $column)
{
    if ($column->isDefault())
    {
        echo $column->getId() . PHP_EOL;
    }
}
```

Код выведет:

```text
ID
TITLE
```

## Смотрите также

- [Column::setDefault](set-default.md)
- [Grid::getVisibleColumnsIds](../../grid/get-visible-columns-ids.md)
