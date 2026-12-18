---
title: Обработать запрос к разделителю SeparatorAction::processRequest
description: Метод Grid\Row\Action\SeparatorAction::processRequest всегда возвращает null — разделитель в меню строки грида не обрабатывает запросы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SeparatorAction::processRequest` обрабатывает запрос к действию строки. Разделитель не обрабатывает запросы, поэтому метод не читает запрос и всегда возвращает `null`.

Метод реализует [Action::processRequest](../action/process-request.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\SeparatorAction`:

```php
public function processRequest(HttpRequest $request): ?Result
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | `Bitrix\Main\HttpRequest` | Задает HTTP-запрос. Метод его не использует |

## Возвращаемое значение

Метод возвращает `null`.

## Особенности

Коллекция строк [Rows](../../rows/index.md) не вызывает этот метод. Коллекция ищет действие по идентификатору из запроса, а у разделителя идентификатора нет. Подробнее — на странице [getId](get-id.md).

## Примеры

**Пример.** Код передает разделителю пустой запрос и выводит результат:

```php
<?php
use Bitrix\Main\Grid\Row\Action\SeparatorAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server([]), [], [], [], []);

var_dump((new SeparatorAction())->processRequest($request));
```

Код выведет `NULL`.

## Смотрите также

- [SeparatorAction::getId](get-id.md)
- [Action::processRequest](../action/process-request.md)
