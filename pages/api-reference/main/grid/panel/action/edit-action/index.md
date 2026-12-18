---
title: Grid\Panel\Action\EditAction — основа действия редактирования строк
description: Абстрактный класс Bitrix\Main\Grid\Panel\Action\EditAction добавляет на панель грида кнопку «Редактировать». Наследник сохраняет отредактированные строки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `EditAction` — основа для действия редактирования строк грида. Класс реализует интерфейс [Action](../action/index.md) не полностью. Он задает идентификатор `edit` и стандартную кнопку «Редактировать». Наследник сохраняет изменения в методе `processRequest`.

Кнопка переводит выбранные строки в режим редактирования и создает кнопки «Сохранить» и «Отменить». Кнопка «Сохранить» отправляет запрос с идентификатором действия `edit` и значениями полей в параметре POST `FIELDS`. Панель [Panel](../../panel/index.md) находит действие по идентификатору и вызывает его метод `processRequest`.

Объект наследника верните из метода [prepareActions](../data-provider/prepare-actions.md) провайдера действий.

Пример готового наследника — `Bitrix\Iblock\Grid\Panel\UI\Actions\Item\EditActionsItem` модуля `iblock`. Он сохраняет поля элементов и разделов инфоблока.

Подробнее о редактировании строк — в разделе «Редактировать строки в таблице» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#inline-edit).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор действия `edit` | |
| [getControl](get-control.md) | Возвращает кнопку «Редактировать» | |

## Как создать действие редактирования {#extend}

Класс не объявляет абстрактных методов, но не реализует метод `processRequest` интерфейса [Action](../action/index.md). Наследник обязан его реализовать.

| Метод | Что делает |
| --- | --- |
| `processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result` | Сохраняет отредактированные строки. Описание — на странице [Action::processRequest](../action/process-request.md) |

Внутри наследника доступен защищенный метод `getRequestRows(HttpRequest $request): array`. Метод возвращает значения полей из параметра `FIELDS` запроса, приведенные к массиву. Ключ первого уровня — идентификатор строки, второго — идентификатор колонки. Если параметра нет, метод возвращает пустой массив. Метод читает параметр и из POST, и из адреса запроса.

Значения в `FIELDS` приходят из браузера. Сохраняйте только колонки, которые разрешено редактировать, и проверяйте права на каждую строку.

Наследник может переопределить методы [getId](get-id.md) и [getControl](get-control.md). Класс не объявляет конструктор. Наследник может объявить свой, чтобы получить зависимости, например сервис сохранения.

## Примеры

**Пример.** Действие сохраняет только колонку `NAME`. Код имитирует запрос кнопки «Сохранить» для двух строк и выводит, что сохранило бы действие:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\EditAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitEditAction extends EditAction
{
    private const EDITABLE_FIELDS = ['NAME'];

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        $saved = [];

        foreach ($this->getRequestRows($request) as $id => $fields)
        {
            $fields = array_intersect_key((array)$fields, array_flip(self::EDITABLE_FIELDS));

            // здесь код проверяет права и сохраняет поля $fields строки $id

            $saved[(int)$id] = $fields;
        }

        return (new Result())->setData(['saved' => $saved]);
    }
}

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    [
        'action_button_demo_units_grid' => 'edit',
        'FIELDS' => [
            5 => ['NAME' => 'Box', 'SORT' => '100'],
            7 => ['NAME' => 'Pallet'],
        ],
    ],
    [],
    []
);

$action = new DemoUnitEditAction();
$result = $action->processRequest($request, false, null);

echo $action::getId() . PHP_EOL;

foreach ($result->getData()['saved'] as $id => $fields)
{
    echo $id . ': ' . implode(', ', array_keys($fields)) . PHP_EOL;
}
```

Код выведет:

```text
edit
5: NAME
7: NAME
```

Действие не сохраняет колонку `SORT`, потому что ее нет в списке разрешенных.

## Смотрите также

- [Grid\Panel\Action\Action](../action/index.md)
- [Grid\Panel\Action\RemoveAction](../remove-action/index.md)
- [Snippet::getEditButton](../../snippet/get-edit-button.md)
- [Grid\Panel\Panel](../../panel/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
