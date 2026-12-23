---
title: Разрешить сортировку по колонке Layout::setSortable
description: Метод Grid\Column\UI\Layout::setSortable включает и выключает признак сортировки по колонке, но не заменяет поле сортировки колонки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Layout::setSortable` включает и выключает признак сортировки по колонке. Признак хранится в объекте разметки и по умолчанию включен.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function setSortable(bool $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Значение `false` запрещает сортировку по колонке, `true` разрешает |

## Возвращаемое значение

Метод возвращает тот же объект `Layout`, поэтому вызовы можно объединять в цепочку.

## Особенности

Значение `true` не включает сортировку для колонки без поля сортировки. Метод [isSortable](is-sortable.md) учитывает и признак, и поле сортировки `getSort`.

Компонент `main.ui.grid` клонирует объект разметки и передает клону признак из параметра компонента `ALLOW_SORT`. Поэтому значение, заданное методом на объекте колонки, при выводе заголовка заменяется.

## Примеры

**Пример.** Код запрещает сортировку для колонки с полем сортировки и пробует включить ее для колонки без поля:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sortable = new Column('PRICE', ['name' => 'Цена', 'sort' => 'PRICE']);
$sortable->getLayout()->setSortable(false);

var_dump($sortable->getLayout()->isSortable());

$withoutSort = new Column('NAME', ['name' => 'Название']);
$withoutSort->getLayout()->setSortable(true);

var_dump($withoutSort->getLayout()->isSortable());
```

Код выведет:

```text
bool(false)
bool(false)
```

## Смотрите также

- [isSortable](is-sortable.md)
- [setSort](../../column/set-sort.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
