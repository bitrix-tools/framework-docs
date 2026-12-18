---
title: Проверить флажок «для всех» группового действия GridRequest::isSelectedAllPanelGroupRows
description: Метод Grid\GridRequest::isSelectedAllPanelGroupRows проверяет, отметил ли пользователь флажок «для всех» для группового действия панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::isSelectedAllPanelGroupRows` проверяет, отметил ли пользователь флажок «для всех» для группового действия панели. Групповое действие [GroupAction](../panel/action/group-action/index.md) объединяет несколько действий. Пользователь выбирает одно из них в списке на панели.

Если на панели нет действия с идентификатором из [getPanelActionId](get-panel-action-id.md), метод [Panel::processRequest](../panel/panel/process-request.md) вызывает групповое действие. Панель передает результат метода `isSelectedAllPanelGroupRows` в параметр `isSelectedAllRows`.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridRequest`:

```php
public function isSelectedAllPanelGroupRows(): bool;
```

## Возвращаемое значение

Метод возвращает `true`, если флажок «для всех» отмечен, иначе `false`.

В классе `Bitrix\Main\Grid\UI\GridRequest` метод возвращает `true`, только если в массиве POST `controls` элемент `action_all_rows_<идентификатор грида>` равен строке `Y`. Если параметра `controls` нет или это не массив, метод возвращает `false`.

## Примеры

**Пример.** Код создает подставной запрос к вложенному действию `demo_archive` группового действия. Запрос передает флажок «для всех» в массиве `controls`:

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
- [Panel::processRequest](../panel/panel/process-request.md)
