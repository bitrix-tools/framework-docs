---
title: Получить идентификатор действия грида GridRequest::getGridActionId
description: Метод Grid\GridRequest::getGridActionId возвращает идентификатор действия самого грида из запроса, например pagination, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getGridActionId` возвращает идентификатор действия самого грида — например, перехода по страницам. По этому идентификатору объект [Grid](../grid/index.md) находит [действие грида](../action/action/index.md) и вызывает его. Идентификаторы действий панели и строк метод не возвращает.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridRequest`:

```php
public function getGridActionId(): ?string;
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия или `null`, если в запросе его нет.

В классе `Bitrix\Main\Grid\UI\GridRequest` метод читает параметр `grid_action` из GET или POST. Если параметр есть и в GET, и в POST, метод возвращает значение из POST.

## Особенности

- Класс [Grid\Context](../context/index.md) проверяет тот же параметр `grid_action`. Компонент `main.ui.grid` передает в этом параметре, например, `pagination` при переходе по страницам и `showpage` при перезагрузке таблицы.
- Грид выполняет действие, только если идентификатор грида из [getGridId](get-grid-id.md) совпадает с идентификатором грида, а в текущем запросе приложения есть правильный идентификатор сессии — параметр `sessid` или заголовок `X-Bitrix-Csrf-Token`.

## Примеры

**Пример.** Код создает подставной запрос к действию навигации и выводит идентификаторы действий грида и панели:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = [
    'grid_id' => 'demo_units_grid',
    'grid_action' => 'pagination',
];
$request = new HttpRequest(new Server([]), $query, [], [], []);

$gridRequest = new GridRequest($request);

var_dump($gridRequest->getGridActionId());
var_dump($gridRequest->getPanelActionId());
```

Код выведет `string(10) "pagination"` и `NULL`.

Второй вызов вернул `NULL`, потому что в запросе нет действия панели.

## Смотрите также

- [GridRequest::getGridId](get-grid-id.md)
- [Grid\Action\Action](../action/action/index.md)
- [Grid::processRequest](../grid/process-request.md)
