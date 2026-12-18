---
title: Задать поле сортировки Column::setSort
description: Метод Grid\Column\Column::setSort задает поле, по которому грид сортирует строки при нажатии на заголовок колонки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setSort` задает поле сортировки колонки. Когда пользователь нажимает на заголовок колонки, грид передает это поле в параметре `by` адреса страницы.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setSort(?string $sort): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sort\* | `string`, `null` | Задает поле сортировки, например `TITLE`. Значение `null` запрещает сортировать по колонке |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Особенности

- У новой колонки поля сортировки нет, и по ней нельзя сортировать.
- Поле сортировки может отличаться от идентификатора колонки. Например, у колонки `OWNER` поле сортировки — `OWNER_NAME`.
- Метод не проверяет, есть ли такое поле в данных. Метод [Grid::getOrmOrder](../../grid/get-orm-order.md) тоже не сверяет сортировку с колонками грида.

## Примеры

**Пример.** Код задает колонке поле сортировки, которое отличается от идентификатора:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column =
    (new Column('OWNER'))
        ->setName('Owner')
        ->setSort('OWNER_NAME')
;

echo $column->getSort();
```

Код выведет `OWNER_NAME`.

## Смотрите также

- [Column::getSort](get-sort.md)
- [Grid::getOrmOrder](../../grid/get-orm-order.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
