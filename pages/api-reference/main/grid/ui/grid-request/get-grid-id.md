---
title: Получить идентификатор грида GridRequest::getGridId
description: 'Метод GridRequest::getGridId возвращает параметр grid_id из GET или POST — идентификатор грида, к которому пришел запрос.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getGridId` возвращает идентификатор грида, к которому пришел запрос. Защищенный метод `processGridActionsRequest` объекта [Grid](../../grid/index.md) сравнивает это значение с идентификатором своего грида и выполняет действие грида, только если они совпали. Остальные методы класса подставляют результат в имена параметров POST.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function getGridId(): ?string
```

## Возвращаемое значение

Метод возвращает строку с идентификатором грида или `null`, если в запросе его нет.

## Особенности

- Метод читает параметр `grid_id` через метод `get` HTTP-запроса. Этот метод ищет значение в объединенном наборе GET и POST, где значения POST перекрывают значения GET с тем же именем. Если параметр есть в обоих наборах, метод возвращает значение из POST.
- Метод [Panel::processRequest](../../panel/panel/process-request.md) и [Rows::processRequest](../../row/rows/process-request.md) не сравнивают идентификатор грида из запроса со своим гридом. Сравнение делает только [Grid::processRequest](../../grid/process-request.md).
- Класс подставляет результат метода в имена параметров POST `action_button_<идентификатор грида>` и `action_all_rows_<идентификатор грида>`. Если в запросе нет `grid_id`, класс ищет параметры `action_button_` и `action_all_rows_` с пустым окончанием.
- Если параметр `grid_id` пришел массивом, например `grid_id[]=demo`, метод выбрасывает `TypeError`: массив не совпадает с типом результата `?string`.

## Примеры

**Пример.** Код создает подставной запрос, в котором `grid_id` есть и в GET, и в POST, и выводит идентификатор грида:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    ['grid_id' => 'demo_query_grid'],
    ['grid_id' => 'demo_units_grid'],
    [],
    []
);

$gridRequest = new GridRequest($request);

echo $gridRequest->getGridId();
```

Код выведет `demo_units_grid` — значение из POST.

## Смотрите также

- [GridRequest::getPanelActionId](get-panel-action-id.md)
- [GridRequest::isSelectedAllPanelRows](is-selected-all-panel-rows.md)
- [Grid::getId](../../grid/get-id.md)
