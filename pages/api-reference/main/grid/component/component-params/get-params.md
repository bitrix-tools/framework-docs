---
title: Получить параметры компонента ComponentParams::getParams
description: Метод Grid\Component\ComponentParams::getParams собирает параметры компонента main.ui.grid из грида, который передали в конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ComponentParams::getParams` возвращает массив параметров компонента `main.ui.grid` для грида, который передали в [конструктор](construct.md). Статический метод [get](get.md) создает объект и вызывает этот метод.

Сигнатура метода в классе `Bitrix\Main\Grid\Component\ComponentParams`:

```php
public function getParams(array $additionParams = []): array
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| additionParams | `array` | Задает дополнительные параметры компонента. Они заменяют параметры с теми же ключами, которые метод собрал из грида. Ключи, которых метод не собирает, попадают в результат как есть. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает массив параметров компонента. Сначала в массиве идут дополнительные параметры, затем параметры из грида, ключей которых нет среди дополнительных.

Параметры из грида:

| Ключ | Значение |
| --- | --- |
| `GRID_ID` | Идентификатор грида — результат [Grid::getId](../../grid/get-id.md) |
| `ROWS` | Строки для вывода — результат [Grid::prepareRows](../../grid/prepare-rows.md) |
| `COLUMNS` | Объекты колонок — результат [Grid::prepareColumns](../../grid/prepare-columns.md) |
| `NAV_OBJECT` | Объект навигации — результат [Grid::getPagination](../../grid/get-pagination.md). Если навигации нет — `null` |
| `TOTAL_ROWS_COUNT` | Общее количество записей из навигации — результат ее метода [getRecordCount](../../../ui/page-navigation/get-record-count.md). Если навигации нет — количество строк в `ROWS` |
| `SHOW_PAGINATION` | `true`, если у грида есть навигация |
| `SHOW_TOTAL_COUNTER` | Всегда `true` |
| `PAGE_SIZES` | Варианты размера страницы из навигации — массивы с ключами `NAME` и `VALUE`, оба значения строкой. Если навигации нет — `null` |
| `SHOW_PAGESIZE` | `true`, если у грида есть навигация |
| `ACTION_PANEL` | Панель групповых действий — массив `['GROUPS' => [['ITEMS' => $controls]]]`, где `$controls` — элементы панели из ее метода `getControls`. Если панели нет — `null` |
| `SHOW_ACTION_PANEL` | `true`, если метод [Grid::getPanel](../../grid/get-panel.md) вернул панель действий |
| `SHOW_ROW_CHECKBOXES` | `true`, если у грида есть панель действий |
| `SHOW_SELECTED_COUNTER` | `true`, если у грида есть панель действий |
| `ALLOW_COLUMNS_SORT` | Всегда `true` |
| `ALLOW_COLUMNS_RESIZE` | Всегда `true` |
| `ALLOW_SORT` | Всегда `true` |
| `AJAX_MODE` | Всегда `'Y'` |
| `AJAX_OPTION_JUMP` | Всегда `'N'` |
| `AJAX_OPTION_STYLE` | Всегда `'N'` |
| `AJAX_OPTION_HISTORY` | Всегда `'N'` |
| `HANDLE_RESPONSE_ERRORS` | Всегда `true` |
| `SHOW_GRID_SETTINGS_MENU` | Всегда `true` |

Назначение параметров описано в статье [Грид main.ui.grid](../../../../../ui/main-ui-grid.md), назначение логических параметров — в разделе [Включить и отключить части таблицы](../../../../../ui/main-ui-grid.md#display-params).

## Особенности

- Вызовите [Grid::setRawRows](../../grid/set-raw-rows.md) до `getParams`, даже если строк нет. Иначе метод `prepareRows` грида выбрасывает `Error`.
- Если у грида есть навигация, передайте в нее количество записей методом [setRecordCount](../../../ui/page-navigation/set-record-count.md) до `getParams`. Иначе `TOTAL_ROWS_COUNT` равен `null`.
- Метод не запоминает результат. При каждом вызове он заново готовит строки грида.
- Ключа `SORT` в результате нет. Компонент берет текущую сортировку из пользовательских настроек грида. Чтобы задать сортировку в коде, передайте ключ `SORT` в `additionParams`.
- Ключ `HANDLE_RESPONSE_ERRORS` разрешает странице вернуть на AJAX-запрос грида JSON с сообщениями вместо HTML. Подробнее — на странице [Context::isShowpageRequest](../../context/is-showpage-request.md).

## Примеры

**Пример.** Код создает объект для грида и отключает счетчик «Всего» и меню настроек. Остальные параметры метод берет из грида:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Component\ComponentParams;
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

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->setRawRows([
    ['ID' => 1, 'TITLE' => 'North'],
]);

$componentParams = new ComponentParams($grid);
$params = $componentParams->getParams([
    'SHOW_TOTAL_COUNTER' => false,
    'SHOW_GRID_SETTINGS_MENU' => false,
]);

echo implode(', ', array_slice(array_keys($params), 0, 4)) . PHP_EOL;
echo var_export($params['SHOW_TOTAL_COUNTER'], true) . PHP_EOL;
echo count($params);
```

Код выведет строки:

```text
SHOW_TOTAL_COUNTER, SHOW_GRID_SETTINGS_MENU, GRID_ID, ROWS
false
22
```

## Смотрите также

- [ComponentParams::get](get.md)
- [ComponentParams::__construct](construct.md)
- [Grid::setRawRows](../../grid/set-raw-rows.md)
