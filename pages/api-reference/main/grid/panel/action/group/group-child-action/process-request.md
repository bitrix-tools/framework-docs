---
title: Обработать запрос к вложенному действию GroupChildAction::processRequest
description: Метод Grid\Panel\Action\Group\GroupChildAction::processRequest обрабатывает запрос к вложенному действию для выбранных строк грида или для всех строк по фильтру.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupChildAction::processRequest` выполняет вложенное действие для выбранных строк. Метод абстрактный — наследник обязан его реализовать.

Если пользователь выбрал это действие в выпадающем списке, метод [GroupAction::processRequest](../../group-action/process-request.md) вызывает этот метод. Групповое действие передает в метод свои аргументы без изменений.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction`:

```php
abstract public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\HttpRequest](../../../../../http-request/index.md) | Задает HTTP-запрос. Выбранные строки — в параметре POST `rows`, значения элементов панели — в параметре POST `controls` |
| isSelectedAllRows\* | `bool` | Указывает, отметил ли пользователь флажок «Для всех». Если отметил, действие обрабатывает все строки по фильтру, а не только выбранные |
| filter\* | [Bitrix\Main\Filter\Filter](../../../../../filter/filter/index.md), `null` | Задает фильтр грида. Если `isSelectedAllRows` равен `true`, получите список строк по этому фильтру |

## Возвращаемое значение

Метод возвращает объект [Result](../../../../../result/index.md) или `null`, если у действия нет результата. Групповое действие возвращает этот результат панели. Если результат — объект `Result`, панель создает из него ответ грида.

## Особенности

- Защищенный метод `getRequestRows` возвращает идентификаторы выбранных строк — массив из параметра POST `rows` или `null`. Значения в массиве — строки из запроса. Приводите их к нужному типу.
- Если на панели есть флажок «Для всех», панель берет значение `isSelectedAllRows` из параметра POST `controls[action_all_rows_<идентификатор грида>]` и передает групповому действию.
- Значения элементов, которые добавил метод `getOnchange`, например поля ввода, приходят в параметре POST `controls` по ключам `NAME` этих элементов.
- Панель проверяет идентификатор сессии до вызова действия. Права пользователя проверяйте в этом методе.

## Примеры

**Пример.** Действие архивирует выбранные строки. Если пользователь отметил флажок «Для всех», действие возвращает ошибку, потому что фильтра нет. Код имитирует запрос для двух строк и запрос «Для всех»:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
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
        $result = new Result();

        if ($isSelectedAllRows)
        {
            if ($filter === null)
            {
                return $result->addError(new Error('Filter is required'));
            }

            // здесь код выбирает строки по фильтру $filter и архивирует их

            return $result;
        }

        $ids = array_map('intval', $this->getRequestRows($request) ?? []);

        // здесь код проверяет права и архивирует строки с идентификаторами $ids

        return $result->setData(['archived' => $ids]);
    }

    protected function getOnchange(): Onchange
    {
        return new Onchange();
    }
}

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    ['rows' => ['5', '7']],
    [],
    []
);

$action = new DemoArchiveChildAction();

$result = $action->processRequest($request, false, null);
echo implode(', ', $result->getData()['archived']) . PHP_EOL;

$result = $action->processRequest($request, true, null);
echo implode(', ', $result->getErrorMessages());
```

Код выведет:

```text
5, 7
Filter is required
```

## Смотрите также

- [GroupAction::processRequest](../../group-action/process-request.md)
- [Action::processRequest](../../action/process-request.md)
- [Panel::processRequest](../../../panel/process-request.md)
