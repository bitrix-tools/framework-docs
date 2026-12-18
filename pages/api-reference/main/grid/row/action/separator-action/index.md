---
title: Grid\Row\Action\SeparatorAction — разделитель в меню строки грида
description: Класс Bitrix\Main\Grid\Row\Action\SeparatorAction добавляет разделитель между пунктами контекстного меню строки грида. У разделителя нет идентификатора и обработчика запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SeparatorAction` добавляет разделитель между пунктами контекстного меню строки грида. Положите объект разделителя между двумя действиями в массиве, который возвращает метод [prepareActions](../data-provider/prepare-actions.md) провайдера действий.

Класс реализует интерфейс [Action](../action/index.md). Метод [getControl](get-control.md) возвращает пункт меню `['SEPARATOR' => true]`. Компонент `main.ui.grid` выводит этот пункт как разделитель. У разделителя нет идентификатора и обработчика запроса, поэтому методы [getId](get-id.md) и [processRequest](process-request.md) возвращают `null`.

Класс финальный (`final`) — наследовать его нельзя. Класс не объявляет конструктор. Объект создайте без аргументов — `new SeparatorAction()`.

Для обычного пункта меню создайте наследника [BaseAction](../base-action/index.md).

## Методы класса {#methods}

Класс реализует методы интерфейса [Action](../action/index.md).

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает `null` — у разделителя нет идентификатора | |
| [processRequest](process-request.md) | Возвращает `null` — разделитель не обрабатывает запрос | |
| [getControl](get-control.md) | Возвращает пункт меню `['SEPARATOR' => true]` | |

## Примеры

**Пример.** Провайдер возвращает пункты `Open` и `Delete` с разделителем между ними. Код выводит пункты меню для одной строки:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Row\Action\SeparatorAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoOpenUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_open_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Open';
    }
}

final class DemoDeleteUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_delete_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Delete';
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoOpenUnitAction(),
            new SeparatorAction(),
            new DemoDeleteUnitAction(),
        ];
    }
}

$provider = new DemoUnitActionsProvider();

foreach ($provider->prepareControls(['ID' => 5]) as $control)
{
    echo (isset($control['SEPARATOR']) ? '---' : $control['TEXT']) . PHP_EOL;
}
```

Код выведет:

```text
Open
---
Delete
```

## Смотрите также

- [Grid\Row\Action\Action](../action/index.md)
- [Grid\Row\Action\BaseAction](../base-action/index.md)
- [Grid\Row\Action\DataProvider](../data-provider/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
