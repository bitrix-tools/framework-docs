---
title: Выполнить компонент GridComponent::executeComponent
description: Метод Grid\Component\GridComponent::executeComponent создает грид, обрабатывает запрос, заполняет навигацию и строки и подключает шаблон компонента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridComponent::executeComponent` выполняет компонент с гридом. Код страницы не вызывает метод напрямую — это делает `$APPLICATION->IncludeComponent`.

Сигнатура метода в классе `Bitrix\Main\Grid\Component\GridComponent`:

```php
public function executeComponent(): void
```

## Возвращаемое значение

Метод ничего не возвращает. Он записывает результат работы в `$arResult`. Описание ключей — в разделе [Что получает шаблон](index.md#result).

## Порядок шагов {#steps}

Метод выполняет шаги в таком порядке:

1. Создает грид методом `createGrid` наследника.
2. Обрабатывает действия грида методом [processRequest](../../grid/process-request.md). Действия могут изменить данные, поэтому выборка идет после них.
3. Вызывает `fillPagination`, чтобы наследник передал в навигацию количество записей.
4. Вызывает `fillRows`, чтобы наследник передал в грид строки.
5. Записывает в `$arResult` грид в ключ `~GRID` и фильтр грида в ключ `~FILTER`.
6. Подключает шаблон компонента.

Подробнее о методах наследника — в разделе [Как создать компонент](index.md#extend).

## Особенности

- Если на втором шаге действие вернуло ошибки или данные, `processRequest` отправляет ответ в JSON и завершает скрипт. Методы `fillPagination` и `fillRows` в этом случае не выполняются.
- Метод не проверяет права и не кеширует результат. Проверку прав добавьте в переопределенный метод до вызова `parent::executeComponent()`. После этого вызова проверка не поможет, потому что метод уже выполнил действия грида.
- Чтобы передать в шаблон свои данные, запишите их в `$this->arResult` до вызова `parent::executeComponent()`. После вызова данные не попадут в шаблон, потому что метод уже вывел его.

## Примеры

**Пример.** Наследник выводит имя каждого своего метода. Код создает объект компонента без `IncludeComponent`, поэтому метод выполняет все шаги, но не ищет шаблон. Так можно увидеть порядок вызовов и содержимое `$arResult`:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Component\GridComponent;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'default' => true],
            'TITLE' => ['name' => 'Title', 'default' => true],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider());
    }
}

final class DemoUnitGridComponent extends GridComponent
{
    protected function createGrid(): Grid
    {
        echo 'createGrid' . PHP_EOL;

        return new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
    }

    protected function fillPagination(Grid $grid): void
    {
        echo 'fillPagination' . PHP_EOL;
    }

    protected function fillRows(Grid $grid): void
    {
        echo 'fillRows' . PHP_EOL;

        $grid->setRawRows([
            ['ID' => 1, 'TITLE' => 'North'],
            ['ID' => 2, 'TITLE' => 'South'],
        ]);
    }
}

$component = new DemoUnitGridComponent();
$component->executeComponent();

echo implode(', ', array_keys($component->arResult)) . PHP_EOL;
echo count($component->arResult['~GRID']->prepareRows()) . PHP_EOL;
var_dump($component->arResult['~FILTER']);
```

Код выведет:

```text
createGrid
fillPagination
fillRows
~GRID, ~FILTER
2
NULL
```

## Смотрите также

- [Grid::processRequest](../../grid/process-request.md)
- [Grid::setRawRows](../../grid/set-raw-rows.md)
- [ComponentParams::get](../component-params/get.md)
