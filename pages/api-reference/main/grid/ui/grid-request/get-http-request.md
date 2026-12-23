---
title: Получить HTTP-запрос GridRequest::getHttpRequest
description: 'Метод GridRequest::getHttpRequest возвращает HTTP-запрос, который передали в конструктор. Из него действия грида, панели и строк читают свои параметры.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getHttpRequest` возвращает исходный HTTP-запрос, из которого создан объект. Грид, панель и строки передают его в метод `processRequest` найденного действия: из этого объекта действие читает свои параметры, например идентификаторы выбранных строк.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
final public function getHttpRequest(): HttpRequest
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\HttpRequest](../../../http-request/index.md) — тот же, который передали в конструктор. Новый объект метод не создает.

## Особенности

- Метод объявлен `final`: наследник не может его переопределить. Остальные методы класса наследник переопределяет свободно.
- Метод не проверяет, что запрос относится к гриду. Он возвращает сохраненный объект при любом содержимом запроса.

## Примеры

**Пример.** Код создает запрос к гриду из подставного HTTP-запроса и читает идентификаторы выбранных строк из исходного запроса:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = [
    'grid_id' => 'demo_units_grid',
    'ID' => ['5', '7'],
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$gridRequest = new GridRequest($request);

var_dump($gridRequest->getHttpRequest() === $request);
echo implode(', ', $gridRequest->getHttpRequest()->getPost('ID'));
```

Код выведет `bool(true)` и `5, 7`.

## Смотрите также

- [GridRequest::__construct](construct.md)
- [Action::processRequest](../../panel/action/action/process-request.md)
- [Grid::processRequest](../../grid/process-request.md)
