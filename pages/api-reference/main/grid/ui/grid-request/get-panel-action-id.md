---
title: Получить идентификатор действия панели GridRequest::getPanelActionId
description: 'Метод GridRequest::getPanelActionId возвращает значение параметра POST action_button с идентификатором грида — идентификатор действия панели.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getPanelActionId` возвращает идентификатор действия панели — кнопки или другого элемента над списком. По этому идентификатору метод [Panel::processRequest](../../panel/panel/process-request.md) находит [действие панели](../../panel/action/action/index.md) и вызывает его.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function getPanelActionId(): ?string
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия или `null`, если в запросе его нет.

## Особенности

- Метод читает параметр POST `action_button_<идентификатор грида>`. Идентификатор грида метод берет из [getGridId](get-grid-id.md). Значение параметра с таким именем в GET метод не учитывает.
- Метод [getRowActionId](get-row-action-id.md) читает тот же параметр POST. Поэтому оба метода всегда возвращают одно значение.
- Если на панели нет действия с этим идентификатором, панель ищет групповое действие [GroupAction](../../panel/action/group-action/index.md). Признак «для всех» для него метод панель берет из [isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md).

## Примеры

**Пример.** Код создает два подставных запроса. Первый передает идентификатор действия в POST, второй — в GET:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
];

$postRequest = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $params, [], []);
$getRequest = new HttpRequest(new Server([]), $params, [], [], []);

var_dump((new GridRequest($postRequest))->getPanelActionId());
var_dump((new GridRequest($getRequest))->getPanelActionId());
```

Код выведет `string(12) "demo_archive"` и `NULL`.

## Смотрите также

- [GridRequest::getRowActionId](get-row-action-id.md)
- [GridRequest::isSelectedAllPanelRows](is-selected-all-panel-rows.md)
- [Panel::processRequest](../../panel/panel/process-request.md)
