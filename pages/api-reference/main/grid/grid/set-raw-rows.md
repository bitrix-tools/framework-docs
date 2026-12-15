---
title: Задать данные строк Grid::setRawRows
description: Метод Grid\Grid::setRawRows передает в грид исходные данные строк — массив или результат запроса getList.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::setRawRows` передает в грид исходные данные строк. Вызывайте его после [processRequest](process-request.md), чтобы в данные попали изменения, которые внесли действия.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function setRawRows(iterable $rawValue): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawValue\* | `iterable` | Задает строки — массив, генератор или результат `getList`. Каждая строка — массив, где ключ — поле, значение — данные поля |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод сразу обходит `rawValue` и сохраняет строки в массив. Повторный вызов заменяет прежние строки.

Грид берет идентификатор строки из поля `ID`. Если в данных его нет, строка останется без идентификатора. На странице [Grid\Row\Rows](../row/rows/index.md) есть пример, который берет идентификатор из другого поля.

## Примеры

**Пример.** Код передает в грид строки из генератора и считает готовые строки:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'sort' => 'ID', 'necessary' => true],
            'TITLE' => ['name' => 'Title', 'sort' => 'TITLE', 'default' => true],
            'QUANTITY' => ['name' => 'Quantity', 'sort' => 'QUANTITY'],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider($this->getSettings()));
    }
}

function getDemoUnits(): iterable
{
    yield ['ID' => 1, 'TITLE' => 'North'];
    yield ['ID' => 2, 'TITLE' => 'South'];
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->setRawRows(getDemoUnits());

echo count($grid->prepareRows());
```

Код выведет `2`.

## Смотрите также

- [Grid::prepareRows](prepare-rows.md)
- [Grid::getOrmParams](get-orm-params.md)
