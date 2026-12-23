---
title: Обработать запрос к пункту с меню MenuAction::processRequest
description: Метод Grid\Row\Action\MenuAction::processRequest всегда возвращает null — пункт с вложенным меню в строке грида не обрабатывает запросы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MenuAction::processRequest` обрабатывает запрос к действию строки. Пункт с вложенным меню не обрабатывает запросы, поэтому метод не читает запрос и всегда возвращает `null`.

Метод реализует [Action::processRequest](../action/process-request.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\MenuAction`:

```php
final public function processRequest(HttpRequest $request): ?Result
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\HttpRequest](../../../../http-request/index.md) | Задает HTTP-запрос. Метод его не использует |

## Возвращаемое значение

Метод возвращает `null`.

## Особенности

- Коллекция строк [Rows](../../rows/index.md) не вызывает этот метод. Коллекция ищет действие по идентификатору из запроса, а у пункта с меню идентификатора нет. Подробнее — на странице [getId](get-id.md).
- Метод не передает запрос вложенным действиям. Он финальный (`final`), поэтому наследник не может добавить такую передачу. Способы обработать запрос — в разделе [Как обработать вложенное действие](index.md#nested-request).

## Примеры

**Пример.** Код передает пункту с меню пустой запрос и выводит результат:

```php
<?php
use Bitrix\Main\Grid\Row\Action\MenuAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoMoreMenuAction extends MenuAction
{
    protected function getText(): string
    {
        return 'More';
    }

    protected function getMenu(): array
    {
        return [];
    }
}

$request = new HttpRequest(new Server([]), [], [], [], []);

var_dump((new DemoMoreMenuAction())->processRequest($request));
```

Код выведет `NULL`.

## Смотрите также

- [MenuAction::getId](get-id.md)
- [Rows::processRequest](../../rows/process-request.md)
