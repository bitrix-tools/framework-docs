---
title: Проверить флажок «для всех» действия панели GridRequest::isSelectedAllPanelRows
description: 'Метод GridRequest::isSelectedAllPanelRows проверяет, что параметр POST action_all_rows с идентификатором грида равен Y, — флажок «для всех» действия панели.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::isSelectedAllPanelRows` проверяет, отметил ли пользователь флажок «для всех» на панели. Если флажок отмечен, действие обрабатывает все строки по фильтру грида, а не только выбранные. Метод [Panel::processRequest](../../panel/panel/process-request.md) передает результат в параметр `isSelectedAllRows` метода `processRequest` действия панели.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function isSelectedAllPanelRows(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если флажок «для всех» отмечен, иначе `false`.

## Особенности

- Метод сравнивает значение параметра POST `action_all_rows_<идентификатор грида>` со строкой `Y` строго. Значения `Y ` с пробелом, `1` и `true` дают `false`. Идентификатор грида метод берет из [getGridId](get-grid-id.md).
- Если параметр передан массивом, метод тоже возвращает `false`: сравнение строгое, массив не равен строке.
- Если в запросе нет `grid_id`, метод ищет параметр `action_all_rows_` с пустым окончанием.
- Для группового действия [GroupAction](../../panel/action/group-action/index.md) панель берет признак другим методом — [isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md).

## Примеры

**Пример.** Код создает два подставных запроса: в первом флажок «для всех» отмечен значением `Y`, во втором — значением `1`:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$marked = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
    'action_all_rows_demo_units_grid' => 'Y',
];
$number = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
    'action_all_rows_demo_units_grid' => '1',
];

$markedRequest = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $marked, [], []);
$numberRequest = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $number, [], []);

var_dump((new GridRequest($markedRequest))->isSelectedAllPanelRows());
var_dump((new GridRequest($numberRequest))->isSelectedAllPanelRows());
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [GridRequest::isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md)
- [GridRequest::getPanelActionId](get-panel-action-id.md)
- [Action::processRequest](../../panel/action/action/process-request.md)
