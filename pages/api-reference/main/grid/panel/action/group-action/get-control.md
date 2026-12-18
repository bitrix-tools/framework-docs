---
title: Получить выпадающий список групповых действий GroupAction::getControl
description: Метод Grid\Panel\Action\GroupAction::getControl возвращает описание выпадающего списка панели грида с пунктами вложенных действий или null, если вложенных действий нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupAction::getControl` возвращает описание выпадающего списка для панели грида. Для этого `getControl` получает вложенные действия из метода `prepareChildItems` наследника и вызывает у каждого метод [getDropdownItem](../group/group-child-action/get-dropdown-item.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\GroupAction`:

```php
public function getControl(): ?array
```

## Возвращаемое значение

Метод возвращает `null`, если `prepareChildItems` вернул пустой массив. Провайдер действий не добавляет такой элемент на панель.

Иначе метод возвращает массив выпадающего списка:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `DROPDOWN` ||
|| ID<br>`string` | Содержит идентификатор `group_action` из метода [getId](get-id.md) ||
|| NAME<br>`string` | Содержит имя `group_action`. Под этим именем значение списка приходит в запросе — в параметре POST `controls[group_action]` ||
|| ITEMS<br>`array` | Содержит пункты списка:
- первый пункт со значением `default` и подписью на текущем языке, на русском — «- действия -». Если пользователь выбирает этот пункт, панель убирает элементы, которые добавил ранее выбранный пункт,
- пункты вложенных действий в порядке из `prepareChildItems` ||
|#

## Особенности

- Чтобы заменить подпись первого пункта, переопределите метод в наследнике. Вызовите `parent::getControl` и замените `NAME` у пункта со значением `default`.
- Метод получает вложенные действия один раз и запоминает их. Повторный вызов строит список из тех же объектов.

## Примеры

**Пример.** Групповое действие показывает пункт `demo_archive` только пользователю с правом изменять записи. Код создает действие для пользователя без права и с правом, затем выводит результат:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
use Bitrix\Main\Grid\Panel\Action\GroupAction;
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveChildAction extends GroupChildAction
{
    public static function getId(): string
    {
        return 'demo_archive';
    }

    public function getName(): string
    {
        return 'Archive';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }

    protected function getOnchange(): Onchange
    {
        return new Onchange([
            ['ACTION' => Actions::RESET_CONTROLS],
            [
                'ACTION' => Actions::CREATE,
                'DATA' => [
                    (new Snippet())->getSendSelectedButton(),
                ],
            ],
        ]);
    }
}

final class DemoUnitGroupAction extends GroupAction
{
    private bool $canEdit;

    public function __construct(bool $canEdit)
    {
        $this->canEdit = $canEdit;
    }

    protected function prepareChildItems(): array
    {
        $items = [];

        if ($this->canEdit)
        {
            $items[] = new DemoArchiveChildAction();
        }

        return $items;
    }
}

var_dump((new DemoUnitGroupAction(false))->getControl());

$control = (new DemoUnitGroupAction(true))->getControl();

echo $control['TYPE'] . ' ' . $control['ID'] . PHP_EOL;

foreach ($control['ITEMS'] as $item)
{
    echo $item['VALUE'] . PHP_EOL;
}
```

Код выведет:

```text
NULL
DROPDOWN group_action
default
demo_archive
```

## Смотрите также

- [GroupChildAction::getDropdownItem](../group/group-child-action/get-dropdown-item.md)
- [Action::getControl](../action/get-control.md)
- [DataProvider::prepareControls](../data-provider/prepare-controls.md)
