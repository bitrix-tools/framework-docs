---
title: Проверить флажок «для всех» действия панели GridRequest::isSelectedAllPanelRows
description: Метод Grid\GridRequest::isSelectedAllPanelRows проверяет, отметил ли пользователь флажок «для всех» на панели грида для действия панели.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::isSelectedAllPanelRows` проверяет, отметил ли пользователь флажок «для всех» на панели. Если флажок отмечен, действие обрабатывает все строки по фильтру грида, а не только выбранные.

Метод [Panel::processRequest](../panel/panel/process-request.md) находит действие по идентификатору из [getPanelActionId](get-panel-action-id.md) и передает результат в параметр `isSelectedAllRows` метода [processRequest](../panel/action/action/process-request.md) этого действия. Для группового действия [GroupAction](../panel/action/group-action/index.md) панель берет признак из метода [isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridRequest`:

```php
public function isSelectedAllPanelRows(): bool;
```

## Возвращаемое значение

Метод возвращает `true`, если флажок «для всех» отмечен, иначе `false`.

В классе `Bitrix\Main\Grid\UI\GridRequest` метод возвращает `true`, только если параметр POST `action_all_rows_<идентификатор грида>` равен строке `Y`. Класс берет идентификатор грида из метода [getGridId](get-grid-id.md).

## Примеры

**Пример.** Код создает подставной запрос, в котором пользователь отметил флажок «для всех», и проверяет флажок:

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

var_dump($gridRequest->isSelectedAllPanelRows());
var_dump($gridRequest->isSelectedAllPanelGroupRows());
```

Код выведет `bool(true)` и `bool(false)`.

Второй вызов вернул `false`, потому что признак для группового действия передают в другом параметре.

## Смотрите также

- [GridRequest::isSelectedAllPanelGroupRows](is-selected-all-panel-group-rows.md)
- [GridRequest::getPanelActionId](get-panel-action-id.md)
- [Action::processRequest](../panel/action/action/process-request.md)
