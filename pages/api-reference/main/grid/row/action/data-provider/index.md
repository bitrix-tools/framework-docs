---
title: Grid\Row\Action\DataProvider — провайдер действий строк грида
description: Абстрактный класс Bitrix\Main\Grid\Row\Action\DataProvider — основа для провайдера, который возвращает действия строк своего грида и собирает из них меню строки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `DataProvider` описывает действия строк грида. Чтобы добавить строкам своего грида контекстное меню, создайте наследника и реализуйте метод [prepareActions](prepare-actions.md). Объект наследника передайте в конструктор коллекции строк [Rows](../../rows/index.md).

Коллекция строк использует провайдер двумя способами:

- для каждой строки вызывает метод [prepareControls](prepare-controls.md) и получает пункты меню,
- находит действие по идентификатору из запроса среди тех, что вернул `prepareActions`, и передает ему запрос.

Действия — объекты, которые реализуют интерфейс [Action](../action/index.md). Для простого пункта меню создайте наследника [BaseAction](../base-action/index.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [prepareActions](prepare-actions.md) | Возвращает действия строк | |
| [prepareControls](prepare-controls.md) | Возвращает пункты меню для одной строки | |

## Как описать действия {#extend}

Конструктор `__construct(?Settings $settings = null)` принимает настройки грида — объект [Settings](../../../settings/index.md). Если провайдеру настройки не нужны, создайте его без аргументов.

Наследник обязан реализовать метод [prepareActions](prepare-actions.md) и может переопределить метод [prepareControls](prepare-controls.md), например чтобы изменить порядок пунктов меню.

Наследник может вызывать защищенные методы класса, но не может переопределить их.

| Метод | Описание |
| --- | --- |
| `getSettings(): Settings` | Возвращает настройки, которые передали в конструктор. Если их не передали, PHP выбрасывает `TypeError` |
| `getActionById(string $id): ?Action` | Возвращает действие с указанным идентификатором или `null`, если такого нет. Для пустой строки возвращает `null`. При первом вызове метод вызывает `prepareActions` и запоминает действия по идентификаторам. Если у двух действий один идентификатор, метод возвращает последнее из них |

## Примеры

**Пример.** Провайдер добавляет пункт `Edit` для всех строк, а пункт `Export` — только для режима вывода в HTML:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Settings;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoEditUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_edit_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Edit';
    }
}

final class DemoExportUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_export_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Export';
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        $actions = [new DemoEditUnitAction()];

        if ($this->getSettings()->isHtmlMode())
        {
            $actions[] = new DemoExportUnitAction();
        }

        return $actions;
    }
}

$modes = [Settings::MODE_HTML, Settings::MODE_EXCEL];
foreach ($modes as $mode)
{
    $provider = new DemoUnitActionsProvider(
        new Settings(['ID' => 'demo_units_grid', 'MODE' => $mode])
    );

    $texts = array_column($provider->prepareControls(['ID' => 5]), 'TEXT');
    echo $mode . ': ' . implode(', ', $texts) . PHP_EOL;
}
```

Код выведет строки `html: Edit, Export` и `excel: Edit`.

## Смотрите также

- [Grid\Row\Action\Action](../action/index.md)
- [Grid\Row\Action\BaseAction](../base-action/index.md)
- [Grid\Row\Rows](../../rows/index.md)
- [Grid\Settings](../../../settings/index.md)
