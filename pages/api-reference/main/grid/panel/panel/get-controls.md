---
title: Получить элементы управления панели Panel::getControls
description: Метод Grid\Panel\Panel::getControls возвращает элементы управления панели грида от всех провайдеров для параметра ACTION_PANEL компонента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Panel::getControls` возвращает описания элементов управления панели — кнопок, флажков, выпадающих списков. Для этого `getControls` вызывает метод [prepareControls](../action/data-provider/prepare-controls.md) у каждого провайдера.

Метод `ComponentParams::get` сам вызывает `getControls` и передает результат в группу `ITEMS` параметра `ACTION_PANEL` компонента `bitrix:main.ui.grid`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Panel`:

```php
public function getControls(): array
```

## Возвращаемое значение

Метод возвращает массив описаний элементов. Каждое описание — массив, который вернул метод [getControl](../action/action/get-control.md) действия. Действия, у которых `getControl` вернул `null`, в массив не попадают. Если провайдеров нет, массив пуст.

## Особенности

- При первом вызове метод собирает элементы от провайдеров и запоминает их. Следующие вызовы возвращают тот же массив.
- Метод объединяет массивы провайдеров оператором `+`. Базовый метод `prepareControls` возвращает массив с ключами-номерами от нуля. Поэтому элементы второго и следующих провайдеров с теми же номерами в результат не попадают. Например, если каждый из двух провайдеров возвращает один элемент, метод вернет только элемент первого провайдера.
- Чтобы на панели были все элементы, возвращайте действия панели из одного провайдера. Другой способ — переопределить `getControls` в наследнике `Panel` и собрать элементы методом `getControl` у каждого действия из [getActions](get-actions.md).
- Провайдеры создают элементы методом `prepareControls`, который заново вызывает `prepareActions`. Если `prepareActions` каждый раз создает новые объекты, объекты действий в `getActions` и в `getControls` — разные.

## Примеры

**Пример.** Провайдер возвращает два действия. У действия экспорта нет элемента на панели, поэтому метод возвращает один элемент:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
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
        return [
            'TYPE' => 'BUTTON',
            'ID' => self::getId(),
            'TEXT' => 'Archive',
        ];
    }
}

final class DemoExportAction implements Action
{
    public static function getId(): string
    {
        return 'demo_export';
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
        return [
            new DemoArchiveAction(),
            new DemoExportAction(),
        ];
    }
}

$panel = new Panel(new DemoUnitPanelProvider());

echo count($panel->getActions()) . ' ' . count($panel->getControls());
```

Код выведет `2 1`: у панели два действия и один элемент.

## Смотрите также

- [DataProvider::prepareControls](../action/data-provider/prepare-controls.md)
- [Action::getControl](../action/action/get-control.md)
- [Grid\Panel\Snippet](../snippet/index.md)
