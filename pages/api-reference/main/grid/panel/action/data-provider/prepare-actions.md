---
title: Получить действия провайдера DataProvider::prepareActions
description: Абстрактный метод Grid\Panel\Action\DataProvider::prepareActions возвращает групповые действия панели грида, которые описывает провайдер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareActions` возвращает действия провайдера. Метод абстрактный — реализуйте его в наследнике.

Панель и сам провайдер вызывают метод в трех местах:

- [Panel::getActions](../../panel/get-actions.md) — при первом обращении к действиям панели,
- [prepareControls](prepare-controls.md) — при каждом вызове, чтобы собрать элементы управления,
- защищенный метод `getActionById` — при первом вызове.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\DataProvider`:

```php
abstract public function prepareActions(): array;
```

## Возвращаемое значение

Метод возвращает массив объектов [Action](../action/index.md). Ключи необязательны, потому что панель берет идентификатор из метода [getId](../action/get-id.md) действия. Если действий нет, верните пустой массив.

## Особенности

- Если грид выводит панель и обрабатывает запрос, панель и провайдер вызывают метод несколько раз. Каждый раз метод создает новые объекты действий. Долгие операции, например запросы к базе данных, выполняйте один раз — в конструкторе провайдера или в самом действии, когда оно обрабатывает запрос.
- Если действие доступно не всем, проверяйте право в методе. Если права нет, не добавляйте действие в массив. Тогда у пользователя не будет элемента на панели, а панель не найдет действие из запроса.

## Примеры

**Пример.** Провайдер добавляет действие архивации, только если в конструктор передали `true`:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
use Bitrix\Main\Grid\Panel\Action\ForAllCheckboxAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveAction implements Action
{
    public static function getId(): string
    {
        return 'demo_archive';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }

    public function getControl(): ?array
    {
        return null;
    }
}

final class DemoUnitPanelProvider extends DataProvider
{
    private bool $canArchive;

    public function __construct(bool $canArchive)
    {
        parent::__construct();

        $this->canArchive = $canArchive;
    }

    public function prepareActions(): array
    {
        $result = [];

        if ($this->canArchive)
        {
            $result[] = new DemoArchiveAction();
        }

        $result[] = new ForAllCheckboxAction();

        return $result;
    }
}

foreach ([true, false] as $canArchive)
{
    $actions = (new DemoUnitPanelProvider($canArchive))->prepareActions();

    echo implode(', ', array_map(static fn (Action $action) => $action::getId(), $actions)) . PHP_EOL;
}
```

Код выведет строки `demo_archive, for_all_checkbox` и `for_all_checkbox`.

## Смотрите также

- [DataProvider::prepareControls](prepare-controls.md)
- [Panel::getActions](../../panel/get-actions.md)
- [Grid\Panel\Action\Action](../action/index.md)
