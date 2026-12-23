---
title: Создать запрос к гриду GridRequestFactory::createFromRequest
description: Метод Grid\UI\Request\GridRequestFactory::createFromRequest создает объект запроса к гриду UI\GridRequest из HTTP-запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridRequestFactory::createFromRequest` создает [запрос к гриду](../../../grid-request/index.md) из HTTP-запроса. Метод [Grid::processRequest](../../../grid/process-request.md) вызывает его в начале обработки и передает результат в обработчики действий.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\Request\GridRequestFactory`:

```php
public function createFromRequest(HttpRequest $request): GridRequest
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\HttpRequest](../../../../http-request/index.md) | Задает HTTP-запрос, из которого объект берет параметры грида |

## Возвращаемое значение

Метод возвращает новый объект [Grid\UI\GridRequest](../../grid-request/index.md). Вызов равносилен коду `new GridRequest($request)`.

## Особенности

- Метод не копирует запрос. Объект запроса к гриду хранит ссылку на переданный `HttpRequest` и при каждом вызове читает параметры из него.
- Чтобы грид использовал свою фабрику, запишите ее в защищенное свойство `gridRequestFactory` грида. Подробнее — в разделе [Как заменить фабрику](index.md#extend).

## Примеры

**Пример.** Код создает запрос к гриду из подставного HTTP-запроса и выводит идентификатор грида и действия панели:

```php
<?php
use Bitrix\Main\Grid\UI\Request\GridRequestFactory;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$gridRequest = (new GridRequestFactory())->createFromRequest($request);

echo get_class($gridRequest) . PHP_EOL;
echo $gridRequest->getGridId() . ': ' . $gridRequest->getPanelActionId();
```

Код выведет `Bitrix\Main\Grid\UI\GridRequest` и `demo_units_grid: demo_archive`.

## Смотрите также

- [Grid\GridRequest](../../../grid-request/index.md)
- [Grid::processRequest](../../../grid/process-request.md)
