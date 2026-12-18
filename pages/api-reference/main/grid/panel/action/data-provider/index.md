---
title: Grid\Panel\Action\DataProvider — провайдер действий панели грида
description: Абстрактный класс Bitrix\Main\Grid\Panel\Action\DataProvider — основа для провайдера, который возвращает групповые действия панели своего грида.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `DataProvider` возвращает действия панели грида. Чтобы задать групповые действия своего грида, создайте наследника и реализуйте метод [prepareActions](prepare-actions.md). Объект наследника передайте в конструктор панели [Panel](../../panel/index.md).

Каждое действие — объект, который реализует интерфейс [Action](../action/index.md). Метод [prepareControls](prepare-controls.md) собирает из действий элементы управления панели.

Ядро содержит готовые действия в пространстве имен `Bitrix\Main\Grid\Panel\Action`. Класс `ForAllCheckboxAction` добавляет на панель флажок «Для всех». Абстрактные классы [EditAction](../edit-action/index.md), [RemoveAction](../remove-action/index.md) и [GroupAction](../group-action/index.md) — основа для действий редактирования, удаления и выпадающего списка групповых действий.

Пример готового провайдера — `Bitrix\Iblock\Grid\Panel\UI\ElementPanelProvider` модуля `iblock`. Он возвращает действия редактирования и удаления, выпадающий список групповых действий и флажок «Для всех».

Подробнее о гриде — в разделе «Использовать серверный слой Grid» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#ispolzovat-servernyj-sloj-grid).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [prepareActions](prepare-actions.md) | Возвращает действия провайдера | |
| [prepareControls](prepare-controls.md) | Возвращает элементы управления действий | |

## Как описать действия {#extend}

Наследник обязан реализовать метод [prepareActions](prepare-actions.md). Наследник может переопределить метод [prepareControls](prepare-controls.md), если элементы панели нужно собрать не из действий.

Конструктор `__construct(?Settings $settings = null)` принимает настройки грида — объект [Settings](../../../settings/index.md). Если провайдеру настройки не нужны, создайте его без аргументов. Наследник может переопределить конструктор, чтобы получить свои зависимости, и вызвать в нем родительский конструктор.

Внутри наследника доступны защищенные финальные методы. Наследник не может их переопределить.

| Метод | Описание |
| --- | --- |
| `getSettings(): Settings` | Возвращает настройки, которые передали в конструктор. Если их не передали, PHP выбрасывает `Error`, потому что свойство с настройками не инициализировано |
| `getActionById(string $id): ?Action` | Возвращает действие провайдера по идентификатору. Для пустой строки и для идентификатора, которого нет среди действий, возвращает `null` |

Метод `getActionById` при первом вызове получает действия из `prepareActions` и запоминает их. Если у нескольких действий один идентификатор, метод возвращает последнее из них.

## Примеры

**Пример.** Провайдер передает идентификатор грида из настроек в действие. Действие строит из него идентификатор кнопки:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Action;
use Bitrix\Main\Grid\Panel\Action\DataProvider;
use Bitrix\Main\Grid\Panel\Action\ForAllCheckboxAction;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveAction implements Action
{
    private string $gridId;

    public function __construct(string $gridId)
    {
        $this->gridId = $gridId;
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
            'ID' => $this->gridId . '_archive',
            'TEXT' => 'Archive',
        ];
    }
}

final class DemoUnitPanelProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoArchiveAction($this->getSettings()->getID()),
            new ForAllCheckboxAction(),
        ];
    }
}

$provider = new DemoUnitPanelProvider(new Settings(['ID' => 'demo_units_grid']));

foreach ($provider->prepareControls() as $control)
{
    echo $control['ID'] . PHP_EOL;
}
```

Код выведет строки `demo_units_grid_archive` и `actallrows_`.

## Смотрите также

- [Grid\Panel\Panel](../../panel/index.md)
- [Grid\Panel\Action\Action](../action/index.md)
- [Grid\Settings](../../../settings/index.md)
- [Grid\Column\DataProvider](../../../column/data-provider/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
