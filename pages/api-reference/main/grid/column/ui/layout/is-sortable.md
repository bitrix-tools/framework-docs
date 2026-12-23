---
title: Проверить сортировку по колонке Layout::isSortable
description: Метод Grid\Column\UI\Layout::isSortable сообщает, разрешена ли сортировка по колонке, и учитывает поле сортировки Column::getSort.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Layout::isSortable` сообщает, разрешена ли сортировка по колонке. Метод учитывает признак сортировки и поле сортировки колонки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function isSortable(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если признак сортировки включен и у колонки задано поле сортировки методом [setSort](../../column/set-sort.md). Иначе возвращает `false`.

Признак сортировки по умолчанию включен. Поэтому у колонки с полем сортировки метод возвращает `true`, пока признак не выключили методом [setSortable](set-sortable.md).

## Особенности

Поле сортировки метод читает в момент вызова. Если задать поле сортировки после проверки, следующий вызов вернет другое значение.

Когда метод возвращает `true`, метод [getCellAttributes](get-cell-attributes.md) добавляет к ячейке заголовка атрибут `aria-sort`. Без поля сортировки атрибута нет даже при включенном признаке.

## Примеры

**Пример.** Код проверяет сортировку у колонки с полем, у колонки без поля и у колонки с выключенным признаком:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$withSort = new Column('PRICE', ['name' => 'Цена', 'sort' => 'PRICE']);

var_dump($withSort->getLayout()->isSortable());

$withoutSort = new Column('NAME', ['name' => 'Название']);

var_dump($withoutSort->getLayout()->isSortable());

$withSort->getLayout()->setSortable(false);

var_dump($withSort->getLayout()->isSortable());
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [setSortable](set-sortable.md)
- [getCellAttributes](get-cell-attributes.md)
- [getSort](../../column/get-sort.md)
