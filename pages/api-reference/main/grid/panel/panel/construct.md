---
title: Создать панель действий Panel::__construct
description: Конструктор Grid\Panel\Panel создает панель групповых действий грида из провайдеров действий.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Panel::__construct` создает панель групповых действий. Провайдеры действий возвращают действия и элементы управления панели.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Panel`:

```php
public function __construct(DataProvider ...$providers)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| providers | [Bitrix\Main\Grid\Panel\Action\DataProvider](../action/data-provider/index.md) | Задает провайдеры действий отдельными аргументами. Без них у панели нет действий и элементов управления |

## Особенности

- Конструктор только запоминает провайдеры. Провайдеры возвращают действия, когда код первый раз вызывает метод [getActions](get-actions.md) или [getControls](get-controls.md).
- Если провайдеров несколько, часть элементов управления может пропасть. Причина и решение — на странице метода [getControls](get-controls.md).

## Примеры

**Пример.** Код создает панель из двух провайдеров и выводит идентификаторы всех действий:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
use Bitrix\Main\Grid\Panel\Action\ForAllCheckboxAction;
use Bitrix\Main\Grid\Panel\Panel;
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
    public function prepareActions(): array
    {
        return [new DemoArchiveAction()];
    }
}

final class DemoCommonPanelProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new ForAllCheckboxAction()];
    }
}

$panel = new Panel(
    new DemoUnitPanelProvider(),
    new DemoCommonPanelProvider()
);

echo implode(', ', array_keys($panel->getActions()));
```

Код выведет `demo_archive, for_all_checkbox`.

## Смотрите также

- [Panel::getActions](get-actions.md)
- [Grid\Panel\Action\DataProvider](../action/data-provider/index.md)
