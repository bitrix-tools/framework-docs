---
title: Создать запрос к гриду GridRequest::__construct
description: 'Конструктор GridRequest::__construct сохраняет HTTP-запрос, из которого методы класса читают параметры компонента main.ui.grid.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `GridRequest::__construct` создает объект запроса к гриду и сохраняет в нем HTTP-запрос. Больше ничего не происходит: параметры класс читает из сохраненного запроса при каждом вызове метода. Так же объект создает фабрика [GridRequestFactory::createFromRequest](../request/grid-request-factory/create-from-request.md).

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridRequest`:

```php
public function __construct(HttpRequest $request)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\HttpRequest](../../../http-request/index.md) | Задает HTTP-запрос, из которого методы класса читают параметры грида |

## Возвращаемое значение

Конструктор не возвращает значение. Результат — новый объект `Bitrix\Main\Grid\UI\GridRequest`.

## Особенности

- Конструктор не копирует запрос и не проверяет его содержимое. Объект хранит ссылку на переданный `HttpRequest`, поэтому значения методов меняются, если запрос изменят после создания объекта.
- Конструктор не проверяет идентификатор сессии. Его проверяет каждый метод `processRequest` функцией `check_bitrix_sessid`.

## Примеры

**Пример.** Код создает запрос к гриду из подставного HTTP-запроса и выводит идентификатор грида, который прочитал объект:

```php
<?php
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = [
    'grid_id' => 'demo_units_grid',
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$gridRequest = new GridRequest($request);

echo get_class($gridRequest) . PHP_EOL;
echo $gridRequest->getGridId();
```

Код выведет `Bitrix\Main\Grid\UI\GridRequest` и `demo_units_grid`.

## Смотрите также

- [GridRequest::getHttpRequest](get-http-request.md)
- [GridRequest::getGridId](get-grid-id.md)
- [GridRequestFactory::createFromRequest](../request/grid-request-factory/create-from-request.md)
