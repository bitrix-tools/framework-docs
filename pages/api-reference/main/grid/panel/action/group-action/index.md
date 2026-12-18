---
title: Grid\Panel\Action\GroupAction — выпадающий список групповых действий
description: Абстрактный класс Bitrix\Main\Grid\Panel\Action\GroupAction добавляет на панель грида выпадающий список групповых действий и передает запрос действию, которое выбрал пользователь.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `GroupAction` — действие панели грида, которое показывает выпадающий список групповых действий. Каждый пункт списка — вложенное действие, наследник [GroupChildAction](../group/group-child-action/index.md). Пользователь выбирает пункт, отмечает строки и применяет действие. Класс `GroupAction` получает запрос и передает его вложенному действию, которое выбрал пользователь.

Класс реализует интерфейс [Action](../action/index.md). Чтобы задать свой список, создайте наследника и реализуйте метод `prepareChildItems`. Объект наследника верните из метода [prepareActions](../data-provider/prepare-actions.md) провайдера действий.

Панель [Panel](../../panel/index.md) вызывает `GroupAction`, если в запросе нет идентификатора действия панели или он не совпал ни с одним действием панели. У всех наследников один идентификатор — `group_action`, поэтому на панели работает только одно групповое действие. Если провайдеры вернули несколько групповых действий, панель вызывает первое из них.

Пример готового наследника — `Bitrix\Iblock\Grid\Panel\UI\Actions\Item\ElementGroupActionsItem` модуля `iblock`. Он собирает список действий с элементами инфоблока по правам пользователя.

Подробнее о гриде — в разделе «Использовать серверный слой Grid» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#ispolzovat-servernyj-sloj-grid).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор группового действия `group_action` | |
| [getControl](get-control.md) | Возвращает выпадающий список вложенных действий | |
| [processRequest](process-request.md) | Передает запрос вложенному действию, которое выбрал пользователь | |

## Как создать групповое действие {#extend}

Наследник обязан реализовать защищенный метод `prepareChildItems(): array`. Метод возвращает массив вложенных действий — объектов наследников [GroupChildAction](../group/group-child-action/index.md). Порядок в массиве задает порядок пунктов в списке. Если действие недоступно пользователю, не добавляйте его в массив.

Класс вызывает `prepareChildItems` один раз — при первом вызове [getControl](get-control.md) или [processRequest](process-request.md) — и запоминает результат.

Методы `getId` и `processRequest` финальные (`final`) — наследник не может их переопределить. Наследник может переопределить метод [getControl](get-control.md), например чтобы заменить подпись первого пункта списка.

Класс не объявляет конструктор. Наследник может объявить свой, чтобы получить зависимости, например настройки грида.

## Примеры

**Пример.** Групповое действие содержит два вложенных действия — `demo_archive` и `demo_restore`. Код выводит пункты списка, затем имитирует запрос, в котором пользователь выбрал `demo_archive` для двух строк:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
use Bitrix\Main\Grid\Panel\Action\GroupAction;
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

abstract class DemoUnitChildAction extends GroupChildAction
{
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

final class DemoArchiveChildAction extends DemoUnitChildAction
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

        return (new Result())->setData(['archived' => count($ids)]);
    }
}

final class DemoRestoreChildAction extends DemoUnitChildAction
{
    public static function getId(): string
    {
        return 'demo_restore';
    }

    public function getName(): string
    {
        return 'Restore';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }
}

final class DemoUnitGroupAction extends GroupAction
{
    protected function prepareChildItems(): array
    {
        return [
            new DemoArchiveChildAction(),
            new DemoRestoreChildAction(),
        ];
    }
}

$action = new DemoUnitGroupAction();

foreach ($action->getControl()['ITEMS'] as $item)
{
    echo $item['VALUE'] . ': ' . $item['NAME'] . PHP_EOL;
}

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

На сайте с русским языком код выведет:

```text
default: - действия -
demo_archive: Archive
demo_restore: Restore
archived: 2
```

Класс сам добавляет первый пункт `default`. Если пользователь выберет этот пункт, панель уберет элементы, которые добавил ранее выбранный пункт, например кнопку «Применить».

## Смотрите также

- [Grid\Panel\Action\Group\GroupChildAction](../group/group-child-action/index.md)
- [Grid\Panel\Action\Action](../action/index.md)
- [Grid\Panel\Action\DataProvider](../data-provider/index.md)
- [Grid\Panel\Panel](../../panel/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
