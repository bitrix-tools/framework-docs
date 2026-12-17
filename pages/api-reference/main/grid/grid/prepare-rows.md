---
title: Получить строки для вывода Grid::prepareRows
description: Метод Grid\Grid::prepareRows готовит исходные данные грида к выводу и возвращает строки для параметра ROWS компонента main.ui.grid.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::prepareRows` готовит данные из [setRawRows](set-raw-rows.md) к выводу и возвращает строки для параметра `ROWS` компонента `main.ui.grid`. Класс [ComponentParams](../component/component-params/index.md) сам вызывает этот метод.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function prepareRows(): array
```

## Возвращаемое значение

Метод возвращает массив строк. Каждая строка — массив с ключами:

#|
|| Ключ | Описание ||
|| data<br>`array` | Содержит исходные данные строки ||
|| id<br>`mixed` | Содержит значение поля `ID`. Ключа нет, если поля нет в данных или его значение — `null` ||
|| actions<br>`array` | Содержит пункты меню строки. Ключа нет, если у коллекции строк нет провайдеров действий ||
|| columns<br>`array` | Содержит значения колонок, которые подготовили сборщики. Ключа нет, если у видимых колонок нет сборщиков ||
|#

## Особенности

Вызовите [setRawRows](set-raw-rows.md) до `prepareRows`, даже если строк нет. Иначе PHP выбрасывает `Error`, потому что данные не заданы. Для пустого грида передайте в `setRawRows` пустой массив.

Метод не запоминает результат и при каждом вызове готовит строки заново.

## Примеры

**Пример.** Грид без своего сборщика возвращает данные без изменений:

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

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->setRawRows([
    ['ID' => 1, 'TITLE' => 'North'],
]);

echo json_encode($grid->prepareRows());
```

Код выведет `[{"data":{"ID":1,"TITLE":"North"},"id":1}]`.

## Смотрите также

- [Grid::setRawRows](set-raw-rows.md)
- [Grid::getRows](get-rows.md)
- [Grid\Row\Rows](../row/rows/index.md)
