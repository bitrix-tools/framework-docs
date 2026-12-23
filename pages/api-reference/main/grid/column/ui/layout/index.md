---
title: Grid\Column\UI\Layout — атрибуты заголовка и контейнера колонки
description: Класс Bitrix\Main\Grid\Column\UI\Layout собирает HTML-атрибуты ячейки заголовка и контейнера колонки грида, признак счетчика с левым выравниванием и признак сортировки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Layout` собирает атрибуты HTML для ячейки заголовка колонки и для ее контейнера. Объект привязан к колонке и читает ее свойства в момент вызова методов `getCellAttributes` и `getContainerAttributes`.

Обычно объект не создают конструктором. Его возвращает метод `getLayout` трейта `Bitrix\Main\Grid\Column\UI\ColumnFields`, строка таблицы «Вид колонки» есть на странице [Grid\Column\Column](../../column/index.md#view). Метод создает объект при первом вызове и дальше возвращает тот же.

Компонент `main.ui.grid` получает объект методом `getLayout`, клонирует его и выводит атрибуты в разметке заголовка. Ширину, цвет, направление сортировки и настройку редактирования колонка хранит сама, поэтому перед выводом их задают методами колонки.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект разметки для колонки | |
| [setHasLeftAlignedCounter](set-has-left-aligned-counter.md) | Задает признак счетчика с левым выравниванием | |
| [isHasLeftAlignedCounter](is-has-left-aligned-counter.md) | Проверяет признак счетчика с левым выравниванием | |
| [setSortable](set-sortable.md) | Разрешает или запрещает сортировку по колонке | |
| [isSortable](is-sortable.md) | Проверяет, разрешена ли сортировка по колонке | |
| [getCellAttributes](get-cell-attributes.md) | Возвращает атрибуты ячейки заголовка | |
| [getContainerAttributes](get-container-attributes.md) | Возвращает атрибуты контейнера колонки | |

## Особенности

- Методы `getCellAttributes` и `getContainerAttributes` возвращают новый объект [`Bitrix\Main\Html\Attributes`](../../../../html/attributes/index.md) при каждом вызове. Значения атрибутов вычисляются в момент вызова по текущим свойствам колонки.
- Компонент `main.ui.grid` клонирует объект разметки и передает клону признак сортировки из параметра компонента `ALLOW_SORT`. Значение, заданное методом `setSortable` на объекте колонки, при выводе заголовка заменяется.
- Признак счетчика с левым выравниванием компонент ставит сам. Если в строке грида в массиве `counters` есть счетчик с типом `left-aligned`, константа `LEFT_ALIGNED` класса `Bitrix\Main\Grid\Counter\Type`, признак получает колонка этого счетчика, у остальных колонок признак сбрасывается.

## Примеры

**Пример.** Код получает объект разметки дважды и выводит атрибуты колонки с сортировкой:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', [
    'name' => 'Цена',
    'sort' => 'PRICE',
    'width' => 200,
]);
$column->setSortState('asc');

$layout = $column->getLayout();

var_dump($layout === $column->getLayout());
var_dump($layout->isSortable());
var_dump($layout->getCellAttributes()->get('aria-sort'));
var_dump($layout->getContainerAttributes()->get('style'));
```

Код выведет:

```text
bool(true)
bool(true)
string(9) "ascending"
string(12) "width:200px;"
```

## Смотрите также

- [Grid\Column\UI\Hint](../hint/index.md)
- [Grid\Column\UI\Icon](../icon/index.md)
- [Grid\Column\Column](../../column/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
