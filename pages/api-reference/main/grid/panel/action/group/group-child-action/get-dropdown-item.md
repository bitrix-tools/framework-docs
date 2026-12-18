---
title: Получить пункт списка групповых действий GroupChildAction::getDropdownItem
description: Метод Grid\Panel\Action\Group\GroupChildAction::getDropdownItem возвращает пункт выпадающего списка групповых действий панели грида — значение, подпись и действия при выборе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GroupChildAction::getDropdownItem` возвращает пункт выпадающего списка групповых действий. Метод [GroupAction::getControl](../../group-action/get-control.md) вызывает его у каждого вложенного действия и добавляет пункты в список.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction`:

```php
public function getDropdownItem(): array
```

## Возвращаемое значение

Метод возвращает массив пункта:

| Ключ | Описание |
| --- | --- |
| VALUE<br>`string` | Содержит идентификатор из метода [getId](get-id.md) |
| NAME<br>`string` | Содержит подпись из метода [getName](get-name.md) |
| ONCHANGE<br>`array`, `null` | Содержит действия панели при выборе пункта — результат метода `toArray` объекта, который вернул защищенный метод `getOnchange` |

Если `getOnchange` вернул объект `Onchange` без действий, ключ `ONCHANGE` содержит `null`. Подробнее — на странице [Onchange::toArray](../../../snippet/onchange/to-array.md).

## Особенности

Наследник может переопределить метод, например чтобы значение пункта отличалось от идентификатора. Метод [GroupAction::processRequest](../../group-action/process-request.md) сравнивает значение из запроса с результатом `getId`, а не с ключом `VALUE`. Поэтому для пункта с другим значением групповое действие не вызывает `processRequest` вложенного действия. Обработайте такой запрос сами, например на клиенте.

## Примеры

**Пример.** При выборе пункта панель убирает элементы предыдущего пункта и добавляет кнопку «Применить». Код выводит значение, подпись и коды действий пункта:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\Group\GroupChildAction;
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

$item = (new DemoArchiveChildAction())->getDropdownItem();

echo $item['VALUE'] . ': ' . $item['NAME'] . PHP_EOL;
echo implode(', ', array_column($item['ONCHANGE'], 'ACTION'));
```

Код выведет:

```text
demo_archive: Archive
RESET_CONTROLS, CREATE
```

## Смотрите также

- [GroupAction::getControl](../../group-action/get-control.md)
- [Grid\Panel\Snippet\Onchange](../../../snippet/onchange/index.md)
- [Snippet::getSendSelectedButton](../../../snippet/get-send-selected-button.md)
