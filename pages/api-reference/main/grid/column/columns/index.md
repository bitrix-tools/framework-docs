---
title: Grid\Column\Columns — коллекция колонок грида
description: Класс Bitrix\Main\Grid\Column\Columns собирает колонки грида от провайдеров, находит колонку по идентификатору и строит список полей для запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Columns` хранит колонки грида. Колонки описывают провайдеры — наследники [DataProvider](../data-provider/index.md). Коллекция объединяет колонки всех провайдеров и решает три задачи:

- возвращает все колонки или одну колонку по идентификатору,
- собирает список полей для параметра `select` метода `getList`,
- отбирает из данных формы значения редактируемых колонок.

Создайте коллекцию в методе `createColumns` своего наследника [Grid](../../grid/index.md). Объект грида передает в метод [getSelect](get-select.md) идентификаторы видимых колонок и получает поля для запроса.

Подробнее — в разделе «Использовать серверный слой Grid» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает коллекцию из провайдеров колонок | |
| [getIterator](get-iterator.md) | Возвращает итератор для обхода колонок в `foreach` | |
| [count](count.md) | Возвращает количество колонок | |
| [getColumn](get-column.md) | Возвращает колонку по идентификатору | |
| [getColumns](get-columns.md) | Возвращает все колонки | |
| [getSelect](get-select.md) | Возвращает список полей для запроса данных | |
| [prepareEditableColumnsValues](prepare-editable-columns-values.md) | Оставляет в массиве только значения редактируемых колонок | |

## Наследование

Класс реализует интерфейсы PHP `IteratorAggregate` и `Countable`, поэтому коллекцию можно обойти в `foreach` и передать в функцию `count`.

Наследник `Columns` может переопределить защищенный метод `prepareColumns(array $columns): array`. Метод получает колонки провайдеров и возвращает итоговый набор. Переопределите его, чтобы убрать колонки или изменить их порядок.

Метод [getColumns](get-columns.md) передает в `prepareColumns` массив с идентификаторами колонок в ключах. Метод [getSelect](get-select.md) с аргументом `providers` передает массив с номерами в ключах. Поэтому в `prepareColumns` определяйте колонку методом `getId` объекта `Column`, а не ключом массива.

## Примеры

**Пример.** Наследник коллекции убирает колонку `OWNER`:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => [
                'name' => 'ID',
                'type' => Type::INT,
                'necessary' => true,
            ],
            'TITLE' => [
                'name' => 'Title',
                'default' => true,
                'editable' => true,
            ],
            'OWNER' => [
                'name' => 'Owner',
                'default' => true,
                'select' => ['OWNER_ID', 'OWNER_NAME'],
            ],
        ]);
    }
}

final class DemoUnitColumns extends Columns
{
    protected function prepareColumns(array $columns): array
    {
        return array_filter(
            $columns,
            static function ($column)
            {
                return $column->getId() !== 'OWNER';
            }
        );
    }
}

$columns = new DemoUnitColumns(new DemoUnitColumnsProvider());

foreach ($columns as $id => $column)
{
    echo $id . ': ' . $column->getName() . PHP_EOL;
}
```

Код выведет строки `ID: ID` и `TITLE: Title`.

## Смотрите также

- [Grid\Column\DataProvider](../data-provider/index.md)
- [Grid\Row\Rows](../../row/rows/index.md)
- [Grid\Grid](../../grid/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
