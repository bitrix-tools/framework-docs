---
title: Grid\UI\Request\GridRequestFactory — фабрика запросов к гриду
description: Класс Bitrix\Main\Grid\UI\Request\GridRequestFactory создает объект запроса к гриду UI\GridRequest из HTTP-запроса. Грид хранит фабрику в защищенном свойстве, наследник грида может ее заменить.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\UI\Request`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `GridRequestFactory` создает [запрос к гриду](../../../grid-request/index.md) из HTTP-запроса. Фабрика возвращает объект класса `Bitrix\Main\Grid\UI\GridRequest`, который читает параметры компонента `main.ui.grid`.

Конструктор [Grid](../../../grid/index.md) создает фабрику и записывает ее в защищенное свойство `gridRequestFactory`. Метод [Grid::processRequest](../../../grid/process-request.md) вызывает [createFromRequest](create-from-request.md) и передает полученный объект в обработчики действий грида, панели и строк.

Код приложения редко вызывает фабрику сам. Объект запроса для [Panel::processRequest](../../../panel/panel/process-request.md) или [Rows::processRequest](../../../row/rows/process-request.md) можно создать и конструктором `UI\GridRequest`. Фабрика нужна, когда грид должен получать свой объект запроса.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromRequest](create-from-request.md) | Создает запрос к гриду из HTTP-запроса | |

## Как заменить фабрику {#extend}

Класс не финальный. Чтобы грид получал свой объект запроса:

1. Создайте наследника класса [UI\GridRequest](../../grid-request/index.md) и переопределите в нем нужные методы. Метод `getHttpRequest` финальный — переопределить его нельзя.
2. Создайте наследника `GridRequestFactory`. Метод `createFromRequest` должен возвращать объект класса `UI\GridRequest` или его наследника — этого требует тип результата в сигнатуре.
3. В конструкторе наследника [Grid](../../../grid/index.md) вызовите родительский конструктор и запишите свою фабрику в свойство `gridRequestFactory`.

Своя фабрика меняет объект запроса для действий грида, панели и строк, потому что метод `Grid::processRequest` передает один объект во все три обработчика.

**Пример.** Наследник грида заменяет фабрику запросов. Фабрика выводит идентификатор грида из каждого запроса. Код вызывает `processRequest` с подставным запросом. Грид проверяет идентификатор сессии в текущем запросе приложения. В этом запросе идентификатора нет, поэтому грид не выполняет действий:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\Grid\UI\GridRequest;
use Bitrix\Main\Grid\UI\Request\GridRequestFactory;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoGridRequestFactory extends GridRequestFactory
{
    public function createFromRequest(HttpRequest $request): GridRequest
    {
        $gridRequest = parent::createFromRequest($request);

        echo 'Request to grid ' . $gridRequest->getGridId() . PHP_EOL;

        return $gridRequest;
    }
}

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'sort' => 'ID', 'necessary' => true],
            'TITLE' => ['name' => 'Title', 'sort' => 'TITLE', 'default' => true],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    public function __construct(Settings $settings)
    {
        parent::__construct($settings);

        $this->gridRequestFactory = new DemoGridRequestFactory();
    }

    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider($this->getSettings()));
    }
}

$post = [
    'grid_id' => 'demo_units_grid',
    'action_button_demo_units_grid' => 'demo_archive',
];
$request = new HttpRequest(new Server(['REQUEST_METHOD' => 'POST']), [], $post, [], []);

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->processRequest($request);

echo 'Grid output';
```

Код выведет `Request to grid demo_units_grid` и `Grid output`.

## Смотрите также

- [Grid\GridRequest](../../../grid-request/index.md)
- [GridResponseFactory](../../response/grid-response-factory/index.md)
- [Grid::processRequest](../../../grid/process-request.md)
