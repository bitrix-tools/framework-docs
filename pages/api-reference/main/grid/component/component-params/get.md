---
title: Получить параметры компонента для грида ComponentParams::get
description: Статический метод Grid\Component\ComponentParams::get собирает из объекта Grid параметры для компонента main.ui.grid.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ComponentParams::get` возвращает массив параметров компонента `main.ui.grid` для грида. Вызов `get` равносилен коду `(new ComponentParams($grid))->getParams($additionParams)`. Метод создает объект и вызывает [getParams](get-params.md) с теми же аргументами.

Сигнатура метода в классе `Bitrix\Main\Grid\Component\ComponentParams`:

```php
public static function get(Grid $grid, array $additionParams = []): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| grid\* | [`Bitrix\Main\Grid\Grid`](../../grid/index.md) | Задает грид, из которого метод берет строки, колонки, навигацию и панель действий |
| additionParams | `array` | Задает дополнительные параметры компонента. Они заменяют параметры с теми же ключами, которые метод собрал из грида. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает массив параметров компонента. Ключи описаны на странице [getParams](get-params.md).

## Особенности

Порядок вызовов на странице с гридом описан в разделе [Как вывести грид](../../grid/index.md#show-grid) на странице класса `Grid`. Вызовите `get` последним, после того как грид обработал запрос и получил данные.

## Примеры

**Пример.** Код страницы обрабатывает действия грида, передает ему данные и подключает компонент. Класс `DemoUnitGrid` — наследник `Grid` с навигацией. Класс `DemoUnitTable` — ORM-класс с данными грида:

```php
use Bitrix\Main\Grid\Component\ComponentParams;
use Bitrix\Main\Grid\Settings;

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->processRequest();

$grid->getPagination()->setRecordCount(
    DemoUnitTable::getCount($grid->getOrmFilter() ?? [])
);
$grid->setRawRows(
    DemoUnitTable::getList($grid->getOrmParams())
);

$APPLICATION->IncludeComponent(
    'bitrix:main.ui.grid',
    '',
    ComponentParams::get($grid, ['SHOW_GRID_SETTINGS_MENU' => false])
);
```

Компонент выводит грид без кнопки настроек в заголовке. Остальные параметры метод берет из грида.

## Смотрите также

- [ComponentParams::getParams](get-params.md)
- [Grid::processRequest](../../grid/process-request.md)
- [Grid::setRawRows](../../grid/set-raw-rows.md)
