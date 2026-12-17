---
title: Grid\Row\Rows — коллекция строк грида
description: Класс Bitrix\Main\Grid\Row\Rows готовит строки грида к выводу, добавляет к ним меню действий и обрабатывает запросы к действиям строк.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Rows` превращает исходные данные в строки для компонента `main.ui.grid` и обрабатывает действия строк. Для этого он использует два вида объектов:

- сборщик строк — наследник [RowAssembler](../row-assembler/index.md), который готовит значения колонок к выводу,
- провайдеры действий — наследники [Row\Action\DataProvider](../action/data-provider/index.md), которые возвращают [действия строк](../action/action/index.md).

Создайте объект `Rows` в методе `createRows` своего наследника [Grid](../../grid/index.md). Объект грида сам вызывает методы [prepareRows](prepare-rows.md) и [processRequest](process-request.md). Если не переопределить `createRows`, грид выводит исходные данные без подготовки и без действий.

Подробнее — в разделе «Использовать серверный слой Grid» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает коллекцию из сборщика строк и провайдеров действий | |
| [prepareRows](prepare-rows.md) | Готовит строки к выводу | |
| [getActions](get-actions.md) | Возвращает действия строк от всех провайдеров | |
| [processRequest](process-request.md) | Обрабатывает запрос к действию строки | |

## Наследование

Наследник `Rows` может переопределить защищенный метод `prepareRow(array $rawValue): array`. Метод получает исходные данные одной строки и возвращает массив с ключами `data`, `id` и `actions`. Переопределите его, если идентификатор строки хранится не в поле `ID`.

## Примеры

**Пример.** Наследник берет идентификатор строки из поля `CODE`:

```php
<?php
use Bitrix\Main\Grid\Row\Assembler\EmptyRowAssembler;
use Bitrix\Main\Grid\Row\Rows;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitRows extends Rows
{
    protected function prepareRow(array $rawValue): array
    {
        $row = parent::prepareRow($rawValue);
        $row['id'] = $rawValue['CODE'];

        return $row;
    }
}

$rows = new DemoUnitRows(new EmptyRowAssembler(['TITLE']));
$result = $rows->prepareRows([
    ['CODE' => 'north', 'TITLE' => 'North'],
]);

echo $result[0]['id'];
```

Код выведет `north`.

## Смотрите также

- [Grid\Row\RowAssembler](../row-assembler/index.md)
- [Grid\Row\Action\Action](../action/action/index.md)
- [Grid\Column\Columns](../../column/columns/index.md)
- [Grid\Grid](../../grid/index.md)
