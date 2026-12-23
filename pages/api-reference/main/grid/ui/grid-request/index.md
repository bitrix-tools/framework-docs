---
title: Grid\UI\GridRequest — запрос к гриду компонента main.ui.grid
description: 'Класс Bitrix\Main\Grid\UI\GridRequest реализует запрос к гриду для компонента main.ui.grid и читает идентификаторы грида и действий из HTTP-запроса.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Grid\UI\GridRequest` читает из HTTP-запроса параметры, которые отправляет компонент `main.ui.grid`: идентификатор грида, идентификатор действия и признак «для всех». Это единственная реализация интерфейса [Grid\GridRequest](../../grid-request/index.md) в ядре.

Создавать объект вручную нужно, когда вы вызываете [Panel::processRequest](../../panel/panel/process-request.md) или [Rows::processRequest](../../row/rows/process-request.md) напрямую: эти методы принимают готовый объект запроса. Если обработку начинает [Grid::processRequest](../../grid/process-request.md), он создает объект сам фабрикой [GridRequestFactory](../request/grid-request-factory/index.md).

Класс подходит и как точка расширения: наследник может переопределить любой метод, кроме `getHttpRequest`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект запроса из HTTP-запроса | |
| [getHttpRequest](get-http-request.md) | Возвращает исходный HTTP-запрос | |
| [getGridId](get-grid-id.md) | Возвращает идентификатор грида из запроса | |
| [getGridActionId](get-grid-action-id.md) | Возвращает идентификатор действия грида | |
| [getPanelActionId](get-panel-action-id.md) | Возвращает идентификатор действия панели | |
| [getRowActionId](get-row-action-id.md) | Возвращает идентификатор действия строки | |
| [isSelectedAllPanelRows](is-selected-all-panel-rows.md) | Проверяет флажок «для всех» для действия панели | |
| [isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md) | Проверяет флажок «для всех» для группового действия панели | |

## Реализация интерфейса {#implementation}

Класс реализует интерфейс [Grid\GridRequest](../../grid-request/index.md). Страницы методов интерфейса описывают контракт, страницы этого класса — откуда реализация берет значения.

| Метод | Откуда берет значение |
| --- | --- |
| `getHttpRequest` | Объект `HttpRequest`, который передали в конструктор |
| `getGridId` | Параметр `grid_id` из GET или POST |
| `getGridActionId` | Параметр `grid_action` из GET или POST |
| `getPanelActionId` | Параметр POST `action_button_<идентификатор грида>` |
| `getRowActionId` | Параметр POST `action_button_<идентификатор грида>` — тот же, что у `getPanelActionId` |
| `isSelectedAllPanelRows` | Параметр POST `action_all_rows_<идентификатор грида>` равен `Y` |
| `isSelectedAllPanelGroupRows` | Параметр POST `controls[action_all_rows_<идентификатор грида>]` равен `Y` |

Идентификатор грида для имен параметров класс берет методом [getGridId](get-grid-id.md).

{% note warning "" %}

Методы `getPanelActionId` и `getRowActionId` читают один и тот же параметр POST и всегда возвращают одно значение. Задавайте действиям панели и строк разные идентификаторы: иначе на запрос к действию строки грид выполнит действие панели, потому что обработку панели вызывает первым.

{% endnote %}

## Как заменить объект запроса {#extend}

Класс не финальный, но метод `getHttpRequest` объявлен `final`. Наследник переопределяет чтение параметров и передается в грид через свою фабрику: создайте наследника [GridRequestFactory](../request/grid-request-factory/index.md), а его объект запишите в защищенное свойство `gridRequestFactory` наследника [Grid](../../grid/index.md). Порядок замены описан в разделе [Как заменить фабрику](../request/grid-request-factory/index.md#extend).

## Примеры

**Пример.** Код создает подставной запрос к действию панели `demo_archive` грида `demo_units_grid` и выводит параметры, которые прочитал класс:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
    'action_all_rows_demo_units_grid' => 'Y',
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$gridRequest = new GridRequest($request);

echo $gridRequest->getGridId() . PHP_EOL;
echo $gridRequest->getPanelActionId() . PHP_EOL;
var_dump($gridRequest->isSelectedAllPanelRows());
```

Код выведет `demo_units_grid`, `demo_archive` и `bool(true)`.

## Смотрите также

- [Grid\GridRequest — интерфейс запроса к гриду](../../grid-request/index.md)
- [GridRequestFactory](../request/grid-request-factory/index.md)
- [Grid::processRequest](../../grid/process-request.md)
