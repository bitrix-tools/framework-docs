---
title: Получить HTTP-запрос GridRequest::getHttpRequest
description: Метод Grid\GridRequest::getHttpRequest возвращает исходный HTTP-запрос, из которого создан запрос к гриду.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequest::getHttpRequest` возвращает исходный HTTP-запрос. Грид, панель и строки передают его в метод `processRequest` найденного действия. Из этого объекта действие читает свои параметры, например идентификаторы выбранных строк.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridRequest`:

```php
public function getHttpRequest(): HttpRequest;
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\HttpRequest](../../http-request/index.md). В классе `Bitrix\Main\Grid\UI\GridRequest` это тот же объект, который передали в конструктор.

## Особенности

В классе `UI\GridRequest` метод финальный — наследник не может его переопределить.

## Примеры

**Пример.** Код создает запрос к гриду из подставного HTTP-запроса и получает из исходного запроса идентификаторы выбранных строк:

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

- [GridRequest::getGridId](get-grid-id.md)
- [Action::processRequest](../panel/action/action/process-request.md)
