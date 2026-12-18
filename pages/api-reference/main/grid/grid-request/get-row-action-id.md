---
title: Получить идентификатор действия строки GridRequest::getRowActionId
description: Метод Grid\GridRequest::getRowActionId возвращает идентификатор действия строки грида из запроса или null. В UI\GridRequest метод читает тот же параметр, что и getPanelActionId.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getRowActionId` возвращает идентификатор действия строки — пункта контекстного меню строки. По этому идентификатору метод [Rows::processRequest](../row/rows/process-request.md) находит [действие строки](../row/action/action/index.md) и вызывает его. Если метод вернул `null`, коллекция строк не ищет действие.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridRequest`:

```php
public function getRowActionId(): ?string;
```

## Возвращаемое значение

Метод возвращает строку с идентификатором действия или `null`, если в запросе его нет.

В классе `Bitrix\Main\Grid\UI\GridRequest` метод читает параметр POST `action_button_<идентификатор грида>` — тот же, что и метод [getPanelActionId](get-panel-action-id.md). Поэтому оба метода всегда возвращают одно значение.

## Особенности

Метод [Grid::processRequest](../grid/process-request.md) обрабатывает действия панели раньше действий строк. Если у панели и у строк есть действия с одинаковым идентификатором, грид вызывает действие панели. Грид вызывает действие строки, только если действие панели вернуло `null`.

{% note warning "" %}

Задавайте действиям строк идентификаторы, которых нет среди действий панели. Иначе по запросу к действию строки грид выполнит действие панели.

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
- [Rows::processRequest](../row/rows/process-request.md)
- [Grid\Row\Action\Action](../row/action/action/index.md)
