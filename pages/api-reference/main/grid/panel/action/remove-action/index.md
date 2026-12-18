---
title: Grid\Panel\Action\RemoveAction — основа действия удаления строк
description: Абстрактный класс Bitrix\Main\Grid\Panel\Action\RemoveAction добавляет на панель грида кнопку «Удалить». Наследник удаляет выбранные строки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `RemoveAction` — основа для действия удаления строк грида. Класс реализует интерфейс [Action](../action/index.md) не полностью. Он задает идентификатор и стандартную кнопку «Удалить». Наследник удаляет строки в методе `processRequest`.

Кнопка запрашивает подтверждение и отправляет запрос с идентификаторами выбранных строк в параметре POST `ID`. Панель [Panel](../../panel/index.md) находит действие по идентификатору из запроса и вызывает его метод `processRequest`.

{% note warning "" %}

Метод [getId](get-id.md) возвращает `remove`, а кнопка «Удалить» отправляет идентификатор действия `delete`. Если наследник не переопределит `getId`, панель не вызовет действие наследника по нажатию кнопки. Подробнее — на странице [getId](get-id.md).

{% endnote %}

Объект наследника верните из метода [prepareActions](../data-provider/prepare-actions.md) провайдера действий.

Пример готового наследника — `Bitrix\Iblock\Grid\Panel\UI\Actions\Item\RemoveActionsItem` модуля `iblock`. Он удаляет элементы и разделы инфоблока. Его метод `getId` возвращает `delete`.

Подробнее о запросе кнопки «Удалить» — в разделе «Обработать действия на сервере» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#server-actions).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает идентификатор действия `remove` | |
| [getControl](get-control.md) | Возвращает кнопку «Удалить» | |

## Как создать действие удаления {#extend}

Класс не объявляет абстрактных методов, но не реализует метод `processRequest` интерфейса [Action](../action/index.md). Наследник обязан его реализовать.

| Метод | Что делает |
| --- | --- |
| `processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result` | Удаляет выбранные строки или все строки по фильтру. Описание — на странице [Action::processRequest](../action/process-request.md) |
| `static getId(): string` | Возвращает идентификатор действия. Если используете стандартную кнопку из [getControl](get-control.md), переопределите метод, чтобы он возвращал `delete` |

Внутри наследника доступен защищенный метод `getRequestRows(HttpRequest $request): ?array`. Метод возвращает массив идентификаторов выбранных строк из параметра POST `ID`. Если параметра нет или он не массив, метод возвращает `null`. Значения в массиве — строки из запроса. Приводите их к нужному типу.

Если пользователь отметил флажок «Для всех», параметр `isSelectedAllRows` равен `true`. Тогда удаляйте строки по фильтру из параметра `filter`, а не по `ID`. В параметре `ID` приходят только строки текущей страницы.

Удаление нельзя отменить. Проверяйте права пользователя на каждую строку в методе `processRequest`.

Наследник может переопределить метод [getControl](get-control.md). Класс не объявляет конструктор. Наследник может объявить свой, чтобы получить зависимости, например идентификатор инфоблока.

## Примеры

**Пример.** Действие удаления получает идентификаторы выбранных строк, но ничего не удаляет. Код имитирует запрос кнопки «Удалить» для двух строк и выводит, какие строки удалило бы действие:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\RemoveAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitRemoveAction extends RemoveAction
{
    public static function getId(): string
    {
        return 'delete';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        if ($isSelectedAllRows)
        {
            // здесь код выбирает строки по фильтру $filter, проверяет права и удаляет строки

            return new Result();
        }

        $ids = array_map('intval', $this->getRequestRows($request) ?? []);

        // здесь код проверяет права и удаляет строки с идентификаторами $ids

        return (new Result())->setData(['removed' => $ids]);
    }
}

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    [
        'action_button_demo_units_grid' => 'delete',
        'ID' => ['5', '7'],
        'action_all_rows_demo_units_grid' => 'N',
    ],
    [],
    []
);

$result = (new DemoUnitRemoveAction())->processRequest($request, false, null);

echo implode(', ', $result->getData()['removed']);
```

Код выведет `5, 7`.

## Смотрите также

- [Grid\Panel\Action\Action](../action/index.md)
- [Grid\Panel\Action\EditAction](../edit-action/index.md)
- [Snippet::getRemoveButton](../../snippet/get-remove-button.md)
- [Grid\Panel\Panel](../../panel/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
