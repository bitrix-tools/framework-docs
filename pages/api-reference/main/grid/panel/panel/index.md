---
title: Grid\Panel\Panel — панель групповых действий грида
description: Класс Bitrix\Main\Grid\Panel\Panel собирает действия панели грида от провайдеров, готовит элементы управления для компонента и обрабатывает запрос к действию.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Panel` описывает панель групповых действий грида — кнопки и флажки над списком, которые работают с выбранными строками. Панель получает [действия](../action/action/index.md) от провайдеров действий — наследников [DataProvider](../action/data-provider/index.md).

Создайте объект `Panel` в методе `createPanel` своего наследника [Grid](../../grid/index.md). Если не переопределить `createPanel`, у грида нет панели. Объект грида сам использует панель:

- метод [Grid::processRequest](../../grid/process-request.md) вызывает метод [processRequest](process-request.md) панели и передает в него фильтр грида,
- метод `ComponentParams::get` передает результат [getControls](get-controls.md) в параметр `ACTION_PANEL` компонента `bitrix:main.ui.grid`.

Если код выводит грид без серверного слоя `Grid`, класс не нужен. Тогда опишите массив `ACTION_PANEL` сами. Класс [Snippet](../snippet/index.md) возвращает готовые элементы.

Подробнее — в разделе «Использовать серверный слой Grid» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#ispolzovat-servernyj-sloj-grid).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает панель из провайдеров действий | |
| [getActions](get-actions.md) | Возвращает действия всех провайдеров | |
| [getControls](get-controls.md) | Возвращает элементы управления для параметра `ACTION_PANEL` | |
| [processRequest](process-request.md) | Обрабатывает запрос к действию панели | |

## Наследование {#inheritance}

Наследник `Panel` может переопределить методы `getControls` и `processRequest`. Метод `getActions` финальный (`final`) — наследник не может его переопределить.

Внутри наследника доступен защищенный финальный метод `getActionById(string $id): ?Action`. Метод возвращает действие из [getActions](get-actions.md) по идентификатору. Для пустой строки и для идентификатора, которого нет среди действий, метод возвращает `null`.

## Примеры

**Пример.** Код создает панель с кнопкой и флажком «Для всех» и выводит тип и идентификатор каждого элемента:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
use Bitrix\Main\Grid\Panel\Action\ForAllCheckboxAction;
use Bitrix\Main\Grid\Panel\Panel;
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
        return null;
    }

    public function getControl(): ?array
    {
        return [
            'TYPE' => 'BUTTON',
            'ID' => self::getId(),
            'TEXT' => 'Archive',
            'ONCHANGE' => [],
        ];
    }
}

final class DemoUnitPanelProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoArchiveAction(),
            new ForAllCheckboxAction(),
        ];
    }
}

$panel = new Panel(new DemoUnitPanelProvider());

$actionPanel = [
    'GROUPS' => [
        [
            'ITEMS' => $panel->getControls(),
        ],
    ],
];

foreach ($actionPanel['GROUPS'][0]['ITEMS'] as $item)
{
    echo $item['TYPE'] . ' ' . $item['ID'] . PHP_EOL;
}
```

Код выведет:

```text
BUTTON demo_archive
CHECKBOX actallrows_
```

Массив `$actionPanel` повторяет формат параметра `ACTION_PANEL` компонента `bitrix:main.ui.grid`. Метод `ComponentParams::get` собирает этот параметр так же.

## Смотрите также

- [Grid\Panel\Action\DataProvider](../action/data-provider/index.md)
- [Grid\Panel\Action\Action](../action/action/index.md)
- [Grid::getPanel](../../grid/get-panel.md)
- [Grid\Panel\Snippet](../snippet/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
