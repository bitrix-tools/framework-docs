---
title: Получить идентификатор действия строки GridRequest::getRowActionId
description: 'Метод GridRequest::getRowActionId возвращает идентификатор действия строки из того же параметра POST action_button, что и метод getPanelActionId.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getRowActionId` возвращает идентификатор действия строки — пункта контекстного меню строки. По этому идентификатору метод [Rows::processRequest](../../row/rows/process-request.md) находит [действие строки](../../row/action/action/index.md) и вызывает его. Если метод вернул `null`, коллекция строк действие не ищет.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function getRowActionId(): ?string
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия или `null`, если в запросе его нет.

## Особенности

- Метод читает параметр POST `action_button_<идентификатор грида>` — тот же, что и метод [getPanelActionId](get-panel-action-id.md). Оба метода всегда возвращают одно значение.
- [Grid::processRequest](../../grid/process-request.md) вызывает обработку панели раньше обработки строк. Если у панели и у строк есть действия с одинаковым идентификатором, грид выполнит действие панели и до строк запрос не дойдет.

{% note warning "" %}

Задавайте действиям строк идентификаторы, которых нет среди действий панели. Иначе на запрос к действию строки грид выполнит действие панели.

{% endnote %}

## Примеры

**Пример.** Код создает подставной запрос к действию `demo_copy` и сравнивает результаты методов `getRowActionId` и `getPanelActionId`:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_copy',
    'id' => 5,
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$gridRequest = new GridRequest($request);

echo $gridRequest->getRowActionId() . PHP_EOL;
var_dump($gridRequest->getRowActionId() === $gridRequest->getPanelActionId());
```

Код выведет `demo_copy` и `bool(true)`.

## Смотрите также

- [GridRequest::getPanelActionId](get-panel-action-id.md)
- [Rows::processRequest](../../row/rows/process-request.md)
- [Grid\Row\Action\Action](../../row/action/action/index.md)
