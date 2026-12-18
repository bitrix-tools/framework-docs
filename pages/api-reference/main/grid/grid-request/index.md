---
title: Grid\GridRequest — запрос к гриду
description: Интерфейс Bitrix\Main\Grid\GridRequest описывает запрос к гриду — идентификатор грида, идентификаторы действий грида, панели и строк и признак «для всех».
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `GridRequest` описывает запрос к гриду. Методы объекта запроса возвращают:

- идентификатор грида, к которому пришел запрос,
- идентификатор действия грида, панели или строки, которое вызвал пользователь,
- признак, отметил ли пользователь флажок «для всех» на панели,
- исходный HTTP-запрос для действий.

Метод [Grid::processRequest](../grid/process-request.md) создает объект запроса фабрикой [GridRequestFactory](../ui/request/grid-request-factory/index.md) и передает его по очереди в обработчики:

1. Защищенный метод `processGridActionsRequest` грида находит действие грида.
2. Метод [Panel::processRequest](../panel/panel/process-request.md) находит действие панели.
3. Метод [Rows::processRequest](../row/rows/process-request.md) находит действие строки.

Если вызываете `Grid::processRequest`, создавать объект запроса не нужно. Если вызываете `Panel::processRequest` или `Rows::processRequest` напрямую, создайте объект запроса сами.

Ядро реализует интерфейс в одном классе — `Bitrix\Main\Grid\UI\GridRequest` для компонента `main.ui.grid`. Страницы методов описывают поведение этой реализации.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getHttpRequest](get-http-request.md) | Возвращает исходный HTTP-запрос | |
| [getGridId](get-grid-id.md) | Возвращает идентификатор грида из запроса | |
| [getGridActionId](get-grid-action-id.md) | Возвращает идентификатор действия грида | |
| [getPanelActionId](get-panel-action-id.md) | Возвращает идентификатор действия панели | |
| [getRowActionId](get-row-action-id.md) | Возвращает идентификатор действия строки | |
| [isSelectedAllPanelRows](is-selected-all-panel-rows.md) | Проверяет, отмечен ли флажок «для всех» для действия панели | |
| [isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md) | Проверяет, отмечен ли флажок «для всех» для группового действия панели | |

## Реализация UI\GridRequest {#implementation}

Класс `Bitrix\Main\Grid\UI\GridRequest` читает параметры, которые отправляет компонент `main.ui.grid`. Конструктор `__construct(HttpRequest $request)` принимает [HTTP-запрос](../../http-request/index.md).

| Метод | Откуда берет значение |
| --- | --- |
| `getGridId` | Параметр `grid_id` из GET или POST |
| `getGridActionId` | Параметр `grid_action` из GET или POST |
| `getPanelActionId` | Параметр POST `action_button_<идентификатор грида>` |
| `getRowActionId` | Параметр POST `action_button_<идентификатор грида>` — тот же, что у `getPanelActionId` |
| `isSelectedAllPanelRows` | Параметр POST `action_all_rows_<идентификатор грида>` равен `Y` |
| `isSelectedAllPanelGroupRows` | Параметр POST `controls[action_all_rows_<идентификатор грида>]` равен `Y` |

Класс берет идентификатор грида для имен параметров из метода [getGridId](get-grid-id.md).

{% note warning "" %}

Методы `getPanelActionId` и `getRowActionId` возвращают одно значение. Если у панели и у строк есть действия с одинаковым идентификатором, грид сначала вызывает действие панели. Грид вызывает действие строки, только если действие панели вернуло `null`. Задавайте действиям панели и строк разные идентификаторы.

{% endnote %}

Объект запроса не проверяет идентификатор сессии. Методы `processRequest` грида, панели и строк проверяют его функцией `check_bitrix_sessid`. Функция проверяет текущий запрос приложения, а не HTTP-запрос из объекта `GridRequest`.

## Как заменить объект запроса {#extend}

Метод `getHttpRequest` в классе `UI\GridRequest` финальный. Остальные методы наследник может переопределить. Грид создает объект запроса фабрикой из защищенного свойства `gridRequestFactory`. Чтобы грид получал свой объект запроса, создайте наследника [GridRequestFactory](../ui/request/grid-request-factory/index.md) и запишите его в это свойство в конструкторе наследника [Grid](../grid/index.md). Подробнее — в разделе [Как заменить фабрику](../ui/request/grid-request-factory/index.md#extend).

## Примеры

**Пример.** Код создает подставной запрос к действию панели `demo_archive` грида `demo_units_grid` и читает его параметры:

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

- [Grid::processRequest](../grid/process-request.md)
- [Grid\GridResponse](../grid-response/index.md)
- [GridRequestFactory](../ui/request/grid-request-factory/index.md)
- [Грид main.ui.grid](../../../../ui/main-ui-grid.md#server-request)
