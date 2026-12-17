---
title: Получить элементы управления провайдера DataProvider::prepareControls
description: Метод Grid\Panel\Action\DataProvider::prepareControls собирает элементы управления панели грида из действий провайдера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareControls` возвращает описания элементов управления панели. Для этого метод вызывает [prepareActions](prepare-actions.md) и у каждого действия — метод [getControl](../action/get-control.md).

Метод [Panel::getControls](../../panel/get-controls.md) сам вызывает `prepareControls` у каждого провайдера.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\DataProvider`:

```php
public function prepareControls(): array
```

## Возвращаемое значение

Метод возвращает массив описаний элементов в порядке действий. Ключи — номера от нуля. Метод пропускает действие, у которого `getControl` вернул `null`. Если действий нет, массив пуст.

## Особенности

- Переопределите метод, если элементы панели нужно собрать не из действий. Например, если нужен элемент, за которым нет действия на сервере.
- Панель объединяет массивы провайдеров по ключам. Если провайдеров у панели несколько, часть элементов может пропасть. Подробнее — на странице метода [Panel::getControls](../../panel/get-controls.md).

## Примеры

**Пример.** Провайдер возвращает два действия. У действия экспорта нет элемента на панели, поэтому метод возвращает один элемент:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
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

$controls = (new DemoUnitPanelProvider())->prepareControls();

echo count($controls) . ' ' . $controls[0]['ID'];
```

Код выведет `1 demo_archive`.

## Смотрите также

- [DataProvider::prepareActions](prepare-actions.md)
- [Action::getControl](../action/get-control.md)
- [Panel::getControls](../../panel/get-controls.md)
