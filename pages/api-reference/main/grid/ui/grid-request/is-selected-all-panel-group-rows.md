---
title: Проверить флажок «для всех» группового действия GridRequest::isSelectedAllPanelGroupRows
description: 'Метод GridRequest::isSelectedAllPanelGroupRows проверяет, что элемент action_all_rows массива POST controls равен Y, — флажок «для всех» группового действия панели.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::isSelectedAllPanelGroupRows` проверяет, отметил ли пользователь флажок «для всех» для группового действия панели. Групповое действие [GroupAction](../../panel/action/group-action/index.md) объединяет несколько действий, и пользователь выбирает одно из них в списке на панели. Метод [Panel::processRequest](../../panel/panel/process-request.md) вызывает групповое действие, когда на панели нет действия с идентификатором из [getPanelActionId](get-panel-action-id.md), и передает результат в параметр `isSelectedAllRows`.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function isSelectedAllPanelGroupRows(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если флажок «для всех» отмечен, иначе `false`.

## Особенности

- Метод читает элемент `action_all_rows_<идентификатор грида>` массива POST `controls` и сравнивает его со строкой `Y` строго. Идентификатор грида метод берет из [getGridId](get-grid-id.md).
- Если в запросе нет параметра `controls`, метод возвращает `false`.
- Параметр POST `action_all_rows_<идентификатор грида>` верхнего уровня метод не читает: его проверяет [isSelectedAllPanelRows](is-selected-all-panel-rows.md). Поэтому в одном запросе признаки для действия панели и для группового действия независимы.

## Примеры

**Пример.** Код создает подставной запрос к вложенному действию `demo_archive` группового действия. Признак «для всех» запрос передает в массиве `controls`:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = [
    'grid_id' => 'demo_units_grid',
    'controls' => [
        'group_action' => 'demo_archive',
        'action_all_rows_demo_units_grid' => 'Y',
    ],
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$gridRequest = new GridRequest($request);

var_dump($gridRequest->isSelectedAllPanelGroupRows());
var_dump($gridRequest->isSelectedAllPanelRows());
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [GridRequest::isSelectedAllPanelRows](is-selected-all-panel-rows.md)
- [Panel::processRequest](../../panel/panel/process-request.md)
- [GroupAction](../../panel/action/group-action/index.md)
