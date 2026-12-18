---
title: Обработать запрос к действию панели Panel::processRequest
description: Метод Grid\Panel\Panel::processRequest находит действие панели грида по запросу, выполняет его и возвращает ответ или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Panel::processRequest` выполняет действие панели из запроса. Метод проверяет CSRF-токен, находит действие по идентификатору и вызывает его метод [processRequest](../action/action/process-request.md). Если действия с таким идентификатором нет, метод вызывает групповое действие — действие с идентификатором `GroupAction::getId()`.

Обычно объект [Grid](../../grid/index.md) сам вызывает этот метод, когда обрабатывает запрос страницы, и отправляет ответ клиенту.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Panel`:

```php
public function processRequest(GridRequest $request, ?Filter $filter): ?GridResponse
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | [Bitrix\Main\Grid\GridRequest](../../grid-request/index.md) | Задает запрос к гриду. Класс `Bitrix\Main\Grid\UI\GridRequest` реализует этот интерфейс для компонента `main.ui.grid` |
| filter\* | [Bitrix\Main\Filter\Filter](../../../filter/filter/index.md), `null` | Задает фильтр грида. Метод передает его в действие без изменений. Если фильтра нет, передайте `null` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Grid\UI\GridResponse`, если действие вернуло `Result`. В ответ попадают тексты ошибок и данные из `Result`. Если `Result` не содержит ни ошибок, ни данных, метод `isSendable` ответа возвращает `false`.

Метод возвращает `null` в остальных случаях:

- в текущем запросе нет правильного CSRF-токена,
- среди действий панели нет действия из запроса и нет группового действия,
- действие вернуло `null`.

## Особенности

- Метод ищет токен в текущем запросе приложения — в параметре `sessid` или в заголовке `X-Bitrix-Csrf-Token`. Для этой проверки метод не использует объект `request`.
- Класс `UI\GridRequest` берет идентификатор действия из параметра POST `action_button_<идентификатор грида>`, а идентификатор грида — из параметра запроса `grid_id`.
- Метод передает найденному действию признак «для всех» из параметра POST `action_all_rows_<идентификатор грида>`, а групповому действию — из параметра `controls[action_all_rows_<идентификатор грида>]`.
- Если метод вернул ответ, метод [Grid::processRequest](../../grid/process-request.md) не обрабатывает действия строк в этом запросе, даже когда ответ пустой.
- Метод не сверяет идентификатор грида из запроса со своим гридом. Если на странице несколько гридов, задавайте их действиям разные идентификаторы.
- Метод не проверяет права пользователя. Проверяйте их в методе `processRequest` своего действия.

## Примеры

**Пример.** Код имитирует запрос к действию панели для двух выбранных строк. Действие возвращает число строк, и метод создает ответ:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
use Bitrix\Main\Grid\Panel\Panel;
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveAction implements Action
{
    public static function getId(): string
    {
        return 'demo_archive';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        $ids = array_map('intval', (array)$request->getPost('ID'));

        // здесь код обрабатывает строки с идентификаторами $ids

        return (new Result())->setData(['count' => count($ids)]);
    }

    public function getControl(): ?array
    {
        return null;
    }
}

final class DemoUnitPanelProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new DemoArchiveAction()];
    }
}

// добавляем токен в текущий запрос только для имитации запроса.
// В рабочем коде токен приходит из формы, не подставляйте его сами
Context::getCurrent()->getRequest()->modifyByQueryString('sessid=' . bitrix_sessid());

$post = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
    'ID' => ['5', '7'],
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$panel = new Panel(new DemoUnitPanelProvider());
$response = $panel->processRequest(new GridRequest($request), null);

var_dump($response?->isSendable());
```

Код выведет `bool(true)`, потому что ответ содержит данные действия.

## Смотрите также

- [Action::processRequest](../action/action/process-request.md)
- [Panel::getActions](get-actions.md)
- [Grid::processRequest](../../grid/process-request.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#server-request)
