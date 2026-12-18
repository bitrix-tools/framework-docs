---
title: Получить идентификатор действия панели GridRequest::getPanelActionId
description: Метод Grid\GridRequest::getPanelActionId возвращает идентификатор действия панели грида из запроса или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getPanelActionId` возвращает идентификатор действия панели — кнопки или другого элемента над списком. По этому идентификатору метод [Panel::processRequest](../panel/panel/process-request.md) находит [действие панели](../panel/action/action/index.md) и вызывает его.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridRequest`:

```php
public function getPanelActionId(): ?string;
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия или `null`, если в запросе его нет.

В классе `Bitrix\Main\Grid\UI\GridRequest` метод читает параметр POST `action_button_<идентификатор грида>`. Класс берет идентификатор грида из метода [getGridId](get-grid-id.md). Метод не учитывает параметр с таким именем в GET.

## Особенности

- Метод [getRowActionId](get-row-action-id.md) в классе `UI\GridRequest` читает тот же параметр. Если у панели и у строк есть действия с одинаковым идентификатором, грид сначала вызывает действие панели.
- Если на панели нет действия с идентификатором из запроса, панель вызывает групповое действие [GroupAction](../panel/action/group-action/index.md). Групповое действие читает идентификатор вложенного действия из параметра POST `controls[group_action]`.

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
- [Panel::processRequest](../panel/panel/process-request.md)
