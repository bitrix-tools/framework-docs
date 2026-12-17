---
title: Получить панель групповых действий Grid::getPanel
description: Метод Grid\Grid::getPanel возвращает панель групповых действий грида или null, если у грида нет панели.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::getPanel` возвращает панель групповых действий. Защищенный метод `createPanel` наследника создает панель.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
final public function getPanel(): ?Panel
```

## Возвращаемое значение

Метод возвращает объект [Panel](../panel/panel/index.md) или `null`, если наследник не переопределил `createPanel`. Метод финальный (`final`) — наследник не может его переопределить.

## Особенности

Грид создает панель при первом вызове и затем возвращает тот же объект. Если `createPanel` вернул `null`, грид не запоминает этот результат и при следующем вызове снова обращается к `createPanel`.

Если панель есть, [ComponentParams::get](../component/component-params/get.md) включает в компоненте панель действий, флажки строк и счетчик выбранных строк.

## Примеры

**Пример.** Наследник создает панель с одним действием. Код выводит идентификаторы действий панели:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider as PanelDataProvider;
use Bitrix\Main\Grid\Panel\Panel;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveAction implements Action
{
    public static function getId(): string
    {
        return 'demo_archive';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return new Result();
    }

    public function getControl(): ?array
    {
        return null;
    }
}

final class DemoUnitPanelProvider extends PanelDataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoArchiveAction(),
        ];
    }
}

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

    protected function createPanel(): ?Panel
    {
        return new Panel(new DemoUnitPanelProvider($this->getSettings()));
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));

echo implode(', ', array_keys($grid->getPanel()->getActions()));
```

Код выведет `demo_archive`.

## Смотрите также

- [Grid::processRequest](process-request.md)
- [Grid\Panel\Action\Action](../panel/action/action/index.md)
- [Как создать свой грид](index.md#create-grid)
