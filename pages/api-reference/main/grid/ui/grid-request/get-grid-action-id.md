---
title: Получить идентификатор действия грида GridRequest::getGridActionId
description: 'Метод GridRequest::getGridActionId возвращает параметр grid_action из GET или POST — идентификатор действия самого грида, например pagination.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getGridActionId` возвращает идентификатор действия самого грида — например, перехода по страницам. По этому идентификатору объект [Grid](../../grid/index.md) находит [действие грида](../../action/action/index.md) и вызывает его. Идентификаторы действий панели и строк метод не возвращает.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function getGridActionId(): ?string
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия или `null`, если в запросе его нет.

## Особенности

- Метод читает параметр `grid_action` через метод `get` HTTP-запроса, поэтому находит значение и в GET, и в POST. Если параметр есть в обоих наборах, метод возвращает значение из POST.
- Значение используется, только когда идентификатор грида из метода [getGridId](get-grid-id.md) совпал с идентификатором грида. Иначе грид не ищет действие.
- Если параметр `grid_action` пришел массивом, метод выбрасывает `TypeError`: массив не совпадает с типом результата `?string`.

## Примеры

**Пример.** Код создает подставной запрос к действию навигации и выводит идентификатор действия грида. После этого тот же объект читает идентификатор действия панели:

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
- [GridRequest::getPanelActionId](get-panel-action-id.md)
- [Grid\Action\Action](../../action/action/index.md)
