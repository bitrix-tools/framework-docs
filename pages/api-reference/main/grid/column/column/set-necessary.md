---
title: Задать, нужны ли поля колонки в запросе всегда Column::setNecessary
description: Метод Grid\Column\Column::setNecessary задает, добавлять ли поля колонки грида в запрос, даже если колонка скрыта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setNecessary` задает, нужны ли поля колонки в запросе всегда. Метод [Columns::getSelect](../columns/get-select.md) добавляет такие поля в результат, даже если колонка скрыта.

Признак нужен, когда значение поля требуется не только для вывода. Например, по полю `ACTIVE` код может выбирать действие строки — «Активировать» или «Деактивировать». Тогда поле нужно и при скрытой колонке.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setNecessary(bool $necessary): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| necessary\* | `bool` | Задает признак. Значение `true` добавляет поля колонки в запрос всегда |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Признак не делает колонку видимой. Видимость по умолчанию задает метод [setDefault](set-default.md).
- Метод [Grid::getOrmSelect](../../grid/get-orm-select.md) учитывает признак через `Columns::getSelect`.

## Примеры

**Пример.** Код выводит поля для запроса. Колонка `ACTIVE` скрыта, но ее поле попадает в результат:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return [
            (new Column('TITLE'))->setDefault(true),
            (new Column('ACTIVE'))->setNecessary(true),
            new Column('CODE'),
        ];
    }
}

$columns = new Columns(new DemoUnitColumnsProvider());

echo implode(', ', $columns->getSelect(['TITLE']));
```

Код выведет `TITLE, ACTIVE`.

## Смотрите также

- [Column::isNecessary](is-necessary.md)
- [Columns::getSelect](../columns/get-select.md)
- [Grid::getOrmSelect](../../grid/get-orm-select.md)
