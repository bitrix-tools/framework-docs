---
title: Grid\Panel\Action\Group\GroupChildAction — пункт списка групповых действий
description: Абстрактный класс Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction описывает вложенное действие — пункт выпадающего списка групповых действий панели грида и обработку запроса к нему.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Action\Group`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `GroupChildAction` описывает вложенное действие — пункт выпадающего списка групповых действий на панели грида. Наследник задает идентификатор и подпись пункта, элементы панели, которые появляются при выборе пункта, и обработку запроса.

Метод `prepareChildItems` наследника [GroupAction](../../group-action/index.md) возвращает вложенные действия. Метод [GroupAction::getControl](../../group-action/get-control.md) строит из них пункты списка, а метод [GroupAction::processRequest](../../group-action/process-request.md) вызывает действие, которое выбрал пользователь.

Класс не реализует интерфейс [Action](../../action/index.md). Поэтому вложенное действие нельзя вернуть из провайдера действий напрямую, только через `GroupAction`.

Пример готовых наследников — классы пространства имен `Bitrix\Iblock\Grid\Panel\UI\Actions\Item\ElementGroup` модуля `iblock`, например `ActivateGroupChild`. Они активируют, деактивируют и перемещают элементы инфоблока.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор вложенного действия | |
| [getName](get-name.md) | Возвращает подпись пункта в списке | |
| [processRequest](process-request.md) | Обрабатывает запрос к вложенному действию | |
| [getDropdownItem](get-dropdown-item.md) | Возвращает пункт выпадающего списка | |

## Как создать вложенное действие {#extend}

Наследник обязан реализовать четыре метода.

| Метод | Что делает |
| --- | --- |
| `static getId(): string` | Возвращает идентификатор действия. Описание — на странице [getId](get-id.md) |
| `getName(): string` | Возвращает подпись пункта. Описание — на странице [getName](get-name.md) |
| `processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result` | Обрабатывает запрос. Описание — на странице [processRequest](process-request.md) |
| `getOnchange(): Onchange` | Возвращает действия панели при выборе пункта — объект [Onchange](../../../snippet/onchange/index.md). Метод защищенный |

Обычно метод `getOnchange` возвращает два действия панели:

- `Actions::RESET_CONTROLS` — убирает элементы, которые добавил ранее выбранный пункт,
- `Actions::CREATE` — добавляет кнопку «Применить» из метода [Snippet::getSendSelectedButton](../../../snippet/get-send-selected-button.md).

Кнопка «Применить» отправляет на сервер выбранные строки и значение списка.

Внутри наследника доступен защищенный метод `getRequestRows(HttpRequest $request): ?array`. Метод возвращает массив идентификаторов выбранных строк из параметра POST `rows`. Если параметра нет или он не массив, метод возвращает `null`. Значения в массиве — строки из запроса. Приводите их к нужному типу.

Наследник может переопределить метод [getDropdownItem](get-dropdown-item.md), например чтобы задать значение пункта, которое отличается от идентификатора.

Класс не объявляет конструктор. Наследник может объявить свой, чтобы получить зависимости, например идентификатор инфоблока.

## Примеры

**Пример.** Вложенное действие архивирует выбранные строки. Код выводит пункт списка и имитирует запрос, в котором пользователь выбрал две строки:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet;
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

        // здесь код проверяет права и архивирует строки с идентификаторами $ids

        return (new Result())->setData(['archived' => count($ids)]);
    }

    protected function getOnchange(): Onchange
    {
        return new Onchange([
            ['ACTION' => Actions::RESET_CONTROLS],
            [
                'ACTION' => Actions::CREATE,
                'DATA' => [
                    (new Snippet())->getSendSelectedButton(),
                ],
            ],
        ]);
    }
}

$action = new DemoArchiveChildAction();

$item = $action->getDropdownItem();
echo $item['VALUE'] . ': ' . $item['NAME'] . PHP_EOL;

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    [
        'controls' => ['group_action' => 'demo_archive'],
        'rows' => ['5', '7'],
    ],
    [],
    []
);

$result = $action->processRequest($request, false, null);

echo 'archived: ' . $result->getData()['archived'];
```

Код выведет:

```text
demo_archive: Archive
archived: 2
```

В гриде код страницы не вызывает вложенное действие напрямую — это делает групповое действие. Пример — на странице [GroupAction](../../group-action/index.md).

## Смотрите также

- [Grid\Panel\Action\GroupAction](../../group-action/index.md)
- [Grid\Panel\Snippet\Onchange](../../../snippet/onchange/index.md)
- [Grid\Panel\Snippet](../../../snippet/index.md)
- [Грид main.ui.grid](../../../../../../../ui/main-ui-grid.md)
