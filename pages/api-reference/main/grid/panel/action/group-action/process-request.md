---
title: Передать запрос вложенному действию GroupAction::processRequest
description: Метод Grid\Panel\Action\GroupAction::processRequest находит вложенное действие, которое пользователь выбрал в выпадающем списке панели грида, и вызывает его обработку запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupAction::processRequest` находит вложенное действие, которое пользователь выбрал в выпадающем списке, и вызывает его метод [processRequest](../group/group-child-action/process-request.md). Метод передает вложенному действию свои аргументы без изменений и возвращает его результат.

Панель [Panel](../../panel/index.md) вызывает метод, если в запросе нет идентификатора действия панели или он не совпал ни с одним действием панели. Метод финальный (`final`) — наследник не может его переопределить.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\GroupAction`:

```php
final public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\HttpRequest](../../../../http-request/index.md) | Задает HTTP-запрос. Метод берет из него идентификатор выбранного действия |
| isSelectedAllRows\* | `bool` | Указывает, отметил ли пользователь флажок «Для всех». Метод передает значение вложенному действию |
| filter\* | [Bitrix\Main\Filter\Filter](../../../../filter/filter/index.md), `null` | Задает фильтр грида. Метод передает его вложенному действию |

## Возвращаемое значение

Метод возвращает результат метода `processRequest` вложенного действия — объект [Result](../../../../result/index.md) или `null`.

Метод возвращает `null` и не вызывает вложенное действие, если:

- в запросе нет параметра POST `controls[group_action]` или его значение пустое, в том числе `'0'`,
- среди вложенных действий нет действия с таким идентификатором, например пользователь не выбрал пункт и в запросе пришло значение `default`.

## Особенности

- Метод берет идентификатор вложенного действия из параметра POST `controls[group_action]` и строго сравнивает его с результатом метода [getId](../group/group-child-action/get-id.md) каждого вложенного действия. Метод вызывает первое совпавшее действие.
- Панель берет значение `isSelectedAllRows` из параметра POST `controls[action_all_rows_<идентификатор грида>]`.
- Метод не проверяет права пользователя и идентификатор сессии. Панель проверяет идентификатор сессии до вызова действия. Права проверяйте в методе `processRequest` вложенного действия.

## Примеры

**Пример.** Код имитирует два запроса к групповому действию. В первом пользователь выбрал действие `demo_archive` для двух строк, во втором оставил пункт `default`:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
use Bitrix\Main\Grid\Panel\Action\GroupAction;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveChildAction extends GroupChildAction
{
    public static function getId(): string
    {
        return 'demo_archive';
    }

    public function getName(): string
    {
        return 'Archive';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        $ids = array_map('intval', $this->getRequestRows($request) ?? []);

        // здесь код архивирует строки с идентификаторами $ids

        return (new Result())->setData(['archived' => $ids]);
    }

    protected function getOnchange(): Onchange
    {
        return new Onchange();
    }
}

final class DemoUnitGroupAction extends GroupAction
{
    protected function prepareChildItems(): array
    {
        return [
            new DemoArchiveChildAction(),
        ];
    }
}

function createDemoRequest(string $actionId): HttpRequest
{
    return new HttpRequest(
        new Server(['REQUEST_METHOD' => 'POST']),
        [],
        [
            'controls' => ['group_action' => $actionId],
            'rows' => ['5', '7'],
        ],
        [],
        []
    );
}

$action = new DemoUnitGroupAction();

$result = $action->processRequest(createDemoRequest('demo_archive'), false, null);
echo implode(', ', $result->getData()['archived']) . PHP_EOL;

var_dump($action->processRequest(createDemoRequest('default'), false, null));
```

Код выведет:

```text
5, 7
NULL
```

## Смотрите также

- [GroupChildAction::processRequest](../group/group-child-action/process-request.md)
- [Action::processRequest](../action/process-request.md)
- [Panel::processRequest](../../panel/process-request.md)
