---
title: Получить настройки грида Grid::getSettings
description: Метод Grid\Grid::getSettings возвращает объект настроек, который передали в конструктор грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getSettings` возвращает настройки, которые передали в конструктор грида. Наследник вызывает его, чтобы передать настройки провайдерам и сборщикам, а код страницы — чтобы изменить режим вывода.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getSettings(): Settings
```

## Возвращаемое значение

Метод возвращает объект [Grid\Settings](../settings/index.md) или его наследника — тот же объект, который передали в конструктор. Метод финальный (`final`) — наследник не может его переопределить.

## Примеры

**Пример.** Код переключает грид в режим Excel до того, как грид создаст колонки:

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
$grid->getSettings()->setMode(Settings::MODE_EXCEL);

var_dump($grid->getSettings()->isExcelMode());
```

Код выведет `bool(true)`.

## Смотрите также

- [Grid\Settings](../settings/index.md)
- [Grid::getOptions](get-options.md)
