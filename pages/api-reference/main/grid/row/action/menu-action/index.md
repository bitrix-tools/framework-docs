---
title: Grid\Row\Action\MenuAction — пункт с вложенным меню для строки грида
description: Абстрактный класс Bitrix\Main\Grid\Row\Action\MenuAction строит пункт контекстного меню строки грида с вложенным меню. Наследник задает подпись и список вложенных действий.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `MenuAction` — основа для пункта контекстного меню строки, который открывает вложенное меню. Используйте его, чтобы собрать под одним пунктом несколько связанных действий.

Класс реализует интерфейс [Action](../action/index.md). Пункт с меню только группирует действия. У него нет идентификатора, и он не обрабатывает запросы.

Объект действия верните из метода [prepareActions](../data-provider/prepare-actions.md) провайдера действий. Для обычного пункта без вложенного меню создайте наследника [BaseAction](../base-action/index.md).

## Методы класса {#methods}

Класс реализует методы интерфейса [Action](../action/index.md).

| Метод | Описание | С версии |
| --- | --- | --- |
| [getId](get-id.md) | Возвращает `null` — у пункта с меню нет идентификатора | |
| [processRequest](process-request.md) | Возвращает `null` — пункт с меню не обрабатывает запрос | |
| [getControl](get-control.md) | Возвращает пункт контекстного меню с вложенными пунктами | |

## Как создать пункт с меню {#extend}

Наследник обязан реализовать два защищенных метода.

| Метод | Что возвращает |
| --- | --- |
| `getText(): string` | Подпись пункта |
| `getMenu(): array` | Массив вложенных действий — объектов [Action](../action/index.md). Это могут быть наследники [BaseAction](../base-action/index.md), разделители [SeparatorAction](../separator-action/index.md) и другие `MenuAction` |

Защищенные свойства задают остальные ключи пункта. Если свойство не задано, ключа в пункте нет.

| Свойство | Тип | Ключ пункта | Описание |
| --- | --- | --- | --- |
| `$className` | `?string` | `ICONCLASS` | Задает CSS-класс пункта |
| `$title` | `?string` | `TITLE` | Задает всплывающую подсказку |

Методы `getId` и `processRequest` финальные — переопределить их нельзя.

## Как обработать вложенное действие {#nested-request}

Коллекция [Rows](../../rows/index.md) ищет действие из запроса только среди тех, которые вернул метод [prepareActions](../data-provider/prepare-actions.md) провайдера. Она не просматривает действия из `getMenu`, поэтому метод `processRequest` вложенного действия сам не сработает.

Выберите один из способов:

- Задайте вложенному действию адрес в свойстве `$href` или JS-код в свойстве `$onclick`. Код отправит запрос своему контроллеру, и обработчик в действии не понадобится.
- Верните из `prepareActions` еще один объект этого же действия, который не показывает пункт. Для этого метод `getControl` второго объекта должен вернуть `null`. Коллекция найдет действие по идентификатору, а в меню первого уровня пункт не появится.

Для второго способа нужен запрос с идентификатором действия. Метод JavaScript `sendRowAction` грида отправляет такой запрос. Соберите код для вызова метода классом `Bitrix\Main\Grid\Row\Action\Control\SendRowActionOnclick` и запишите этот код в свойство `$onclick` вложенного действия.

В методе `processRequest` проверяйте права пользователя и данные запроса. Коллекция проверяет только идентификатор сессии.

## Примеры {#example}

**Пример.** Действие архивации находится во вложенном меню и обрабатывает запрос на сервере. Провайдер возвращает его дважды — внутри меню и отдельно, без пункта. Код выводит JS-код вложенного пункта и идентификаторы действий, которые найдет коллекция строк:

```php
<?php
use Bitrix\Main\Engine\CurrentUser;
use Bitrix\Main\Error;
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\Grid\Row\Action\Control\SendRowActionOnclick;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Row\Action\MenuAction;
use Bitrix\Main\Grid\Row\Assembler\EmptyRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveUnitAction extends BaseAction
{
    public function __construct(private bool $isVisible = true)
    {
    }

    public static function getId(): ?string
    {
        return 'demo_archive_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        $result = new Result();

        if (!CurrentUser::get()->isAdmin())
        {
            return $result->addError(new Error('Access denied'));
        }

        // Здесь код архивирует запись с идентификатором (int)$request->getPost('id')

        return $result;
    }

    protected function getText(): string
    {
        return 'Archive';
    }

    public function getControl(array $rawFields): ?array
    {
        if (!$this->isVisible)
        {
            return null;
        }

        $this->onclick = (string)new SendRowActionOnclick(
            $this,
            ['id' => (int)$rawFields['ID']],
            'demo_units_grid'
        );

        return parent::getControl($rawFields);
    }
}

final class DemoMoreMenuAction extends MenuAction
{
    protected function getText(): string
    {
        return 'More';
    }

    protected function getMenu(): array
    {
        return [new DemoArchiveUnitAction()];
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoMoreMenuAction(),
            new DemoArchiveUnitAction(false),
        ];
    }
}

$provider = new DemoUnitActionsProvider();
$controls = $provider->prepareControls(['ID' => 5]);
echo $controls[0]['MENU'][0]['ONCLICK'] . PHP_EOL;

$rows = new Rows(new EmptyRowAssembler([]), $provider);
echo json_encode(array_keys($rows->getActions()));
```

Код выведет:

```text
BX.Main.gridManager.getInstanceById("demo_units_grid").sendRowAction("demo_archive_unit", {"id":5})
["","demo_archive_unit"]
```

Пустой ключ принадлежит пункту с меню, потому что его метод `getId` возвращает `null`.

## Смотрите также

- [Grid\Row\Action\BaseAction](../base-action/index.md)
- [Grid\Row\Action\SeparatorAction](../separator-action/index.md)
- [Grid\Row\Action\DataProvider](../data-provider/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
