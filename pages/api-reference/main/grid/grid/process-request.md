---
title: Обработать запрос к действиям грида Grid::processRequest
description: Метод Grid\Grid::processRequest находит в запросе действие грида, панели или строк, выполняет его и при необходимости отправляет ответ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Grid::processRequest` обрабатывает запрос к действиям грида, панели и строк. Вызывайте его до выборки данных. Действие может изменить записи, а навигация получает номер страницы.

Сигнатура метода в классе `Bitrix\Main\Grid\Grid`:

```php
public function processRequest(?HttpRequest $request = null): void
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| request | [Bitrix\Main\HttpRequest](../../http-request/index.md), `null` | Задает HTTP-запрос. По умолчанию — `null`. В этом случае метод берет текущий запрос |

## Возвращаемое значение

Метод ничего не возвращает. Если действие вернуло ошибки или данные, метод очищает буфер вывода, отправляет ответ в JSON и завершает скрипт. В остальных случаях страница продолжает работу и выводит грид.

## Особенности

Метод ищет действие в таком порядке:

1. Действие грида — по параметру `grid_action`. Параметр `grid_id` должен совпадать с идентификатором грида.
2. Действие панели — по параметру POST `action_button_<grid_id>`. Если такого действия в панели нет, но есть групповое действие [GroupAction](../panel/action/group-action/index.md), панель ищет его вложенное действие по параметру POST `controls[group_action]`.
3. Действие строки — по параметру POST `action_button_<grid_id>`.

Если действие вернуло `Result`, поиск заканчивается. Если действие не нашлось или вернуло `null`, метод переходит к следующему шагу.

Метод выполняет действия, только если в текущем запросе приложения есть токен CSRF — в параметре `sessid` или заголовке `X-Bitrix-Csrf-Token`. Метод не проверяет токен из объекта `request`.

{% note warning "" %}

Для действий панели и строк метод не сравнивает `grid_id` с идентификатором грида. Если на странице два грида с одинаковыми идентификаторами действий, грид может выполнить свое действие по запросу к чужому гриду. Вызывайте `processRequest` только у того грида, чей идентификатор пришел в `grid_id`, или задайте действиям разные идентификаторы.

{% endnote %}

Действие навигации читает номер страницы из текущего запроса приложения. Если передать в метод другой объект запроса, действие навигации вызовет предупреждение PHP `E_USER_WARNING`.

## Примеры

**Пример.** Наследник добавляет свое действие грида. Код имитирует запрос к этому действию и вызывает `processRequest`:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Grid\Action\Action;
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoRefreshAction implements Action
{
    public static function getId(): string
    {
        return 'demo_refresh';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        echo 'Refresh unit ' . (int)$request->get('unit') . PHP_EOL;

        return new Result();
    }
}

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'sort' => 'ID', 'necessary' => true],
            'TITLE' => ['name' => 'Title', 'sort' => 'TITLE', 'default' => true],
            'QUANTITY' => ['name' => 'Quantity', 'sort' => 'QUANTITY'],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider($this->getSettings()));
    }

    protected function getActions(): array
    {
        $actions = parent::getActions();
        $actions[] = new DemoRefreshAction();

        return $actions;
    }
}

$query = http_build_query([
    'sessid' => bitrix_sessid(),
    'grid_id' => 'demo_units_grid',
    'grid_action' => 'demo_refresh',
    'unit' => 3,
]);
Context::getCurrent()->getRequest()->modifyByQueryString($query);

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->processRequest();

echo 'Grid output';
```

Код выведет `Refresh unit 3` и `Grid output`. Действие вернуло пустой `Result`, поэтому скрипт продолжил работу.

## Смотрите также

- [Grid\Action\Action](../action/action/index.md)
- [Grid\Panel\Action\Action](../panel/action/action/index.md)
- [Grid\Row\Action\Action](../row/action/action/index.md)
- [Как вывести грид](index.md#show-grid)
