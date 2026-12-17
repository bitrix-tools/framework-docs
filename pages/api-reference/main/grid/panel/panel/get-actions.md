---
title: Получить действия панели Panel::getActions
description: Метод Grid\Panel\Panel::getActions возвращает действия панели грида от всех провайдеров с идентификаторами в ключах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Panel::getActions` возвращает действия панели от всех провайдеров. По этому списку метод [processRequest](process-request.md) находит действие из запроса.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Panel`:

```php
final public function getActions(): array
```

## Возвращаемое значение

Метод возвращает массив объектов [Action](../action/action/index.md). Ключи — идентификаторы, которые возвращает метод [getId](../action/action/get-id.md) действия. Порядок — как у провайдеров в конструкторе и у действий в их методах [prepareActions](../action/data-provider/prepare-actions.md). Если провайдеров нет, массив пуст.

## Особенности

- Если у нескольких действий один идентификатор, в массив попадает первое из них.
- При первом вызове метод собирает действия от провайдеров и запоминает их. Следующие вызовы возвращают те же объекты.
- Метод финальный (`final`) — наследник `Panel` не может его переопределить.

## Примеры

**Пример.** Два провайдера возвращают действие с одним идентификатором. Код выводит число действий и текст кнопки действия, которое попало в панель:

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
    private string $text;

    public function __construct(string $text)
    {
        $this->text = $text;
    }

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
            'TEXT' => $this->text,
        ];
    }
}

final class DemoUnitPanelProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new DemoArchiveAction('Archive')];
    }
}

final class DemoCommonPanelProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new DemoArchiveAction('Move to archive')];
    }
}

$panel = new Panel(
    new DemoUnitPanelProvider(),
    new DemoCommonPanelProvider()
);
$actions = $panel->getActions();

echo count($actions) . ' ' . $actions['demo_archive']->getControl()['TEXT'];
```

Код выведет `1 Archive`.

## Смотрите также

- [Panel::processRequest](process-request.md)
- [Panel::getControls](get-controls.md)
- [Grid\Panel\Action\Action](../action/action/index.md)
