---
title: Grid\Column\Column — колонка грида
description: Класс Bitrix\Main\Grid\Column\Column описывает колонку грида — идентификатор, тип, название, сортировку, поля для запроса и настройку редактирования.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Column` описывает одну колонку грида — идентификатор, тип, название, поле сортировки, поля для запроса данных и настройку редактирования.

Обычно колонки создает провайдер колонок — наследник [DataProvider](../data-provider/index.md). Его защищенный метод `createColumns` превращает массив описаний в объекты `Column`. Коллекция [Columns](../columns/index.md) собирает колонки всех провайдеров, а метод [Columns::getColumn](../columns/get-column.md) возвращает колонку по идентификатору.

Объект `Column` можно передать и прямо в параметр `COLUMNS` компонента `bitrix:main.ui.grid` вместо массива колонки. Компонент принимает в этом параметре и массивы, и объекты.

Методы `set*` возвращают тот же объект, поэтому вызовы можно объединить в цепочку.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает колонку по идентификатору и массиву параметров | |
| [setId](set-id.md) | Задает идентификатор колонки | |
| [getId](get-id.md) | Возвращает идентификатор колонки | |
| [setType](set-type.md) | Задает тип колонки | |
| [getType](get-type.md) | Возвращает тип колонки | |
| [setName](set-name.md) | Задает название колонки | |
| [getName](get-name.md) | Возвращает название колонки | |
| [setDefault](set-default.md) | Задает, показывать ли колонку по умолчанию | |
| [isDefault](is-default.md) | Проверяет, показывается ли колонка по умолчанию | |
| [setNecessary](set-necessary.md) | Задает, нужны ли поля колонки в запросе, даже если колонка скрыта | |
| [isNecessary](is-necessary.md) | Проверяет, нужны ли поля колонки в запросе всегда | |
| [setEditable](set-editable.md) | Разрешает или запрещает редактировать значения колонки | |
| [getEditable](get-editable.md) | Возвращает настройку редактирования колонки | |
| [isEditable](is-editable.md) | Проверяет, можно ли редактировать значения колонки | |
| [setMultiple](set-multiple.md) | Отмечает колонку как множественную | |
| [isMultiple](is-multiple.md) | Проверяет, отмечена ли колонка как множественная | |
| [setSort](set-sort.md) | Задает поле сортировки | |
| [getSort](get-sort.md) | Возвращает поле сортировки | |
| [setSelect](set-select.md) | Задает поля для запроса данных | |
| [getSelect](get-select.md) | Возвращает поля для запроса данных | |

## Значения по умолчанию {#defaults}

| Свойство | Значение у новой колонки | Метод |
| --- | --- | --- |
| Тип | `text` — константа `Type::TEXT` | [setType](set-type.md) |
| Название | `null` | [setName](set-name.md) |
| Показ по умолчанию | `false` | [setDefault](set-default.md) |
| Поля в запросе всегда | `false` | [setNecessary](set-necessary.md) |
| Редактирование | нет настройки, `null` | [setEditable](set-editable.md) |
| Множественная колонка | `false` | [setMultiple](set-multiple.md) |
| Поле сортировки | `null` | [setSort](set-sort.md) |
| Поля для запроса | идентификатор колонки | [setSelect](set-select.md) |

## Вид колонки {#view}

Класс использует трейт `Bitrix\Main\Grid\Column\UI\ColumnFields`. Трейт добавляет методы вида колонки. Компонент `main.ui.grid` вызывает эти методы. Ключи `align`, `width`, `title`, `color`, `sticked` и другие в массиве параметров [конструктора](construct.md) задают часть этих свойств. Ключи описаны в разделе «Описать колонки» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md).

Методы `set*` трейта возвращают тот же объект.

| Метод | Описание |
| --- | --- |
| `setAlign`, `getAlign` | Задает и возвращает выравнивание текста в ячейках. Если выравнивание не задали, `getAlign` возвращает `left` |
| `setTitle`, `getTitle` | Задает и возвращает текст всплывающей подсказки колонки. По умолчанию — `null` |
| `setWidth`, `getWidth` | Задает и возвращает ширину колонки в пикселях — `int` или `null`. По умолчанию — `null` |
| `setResizeable`, `isResizeable` | Задает и проверяет, можно ли менять ширину колонки. По умолчанию — `true` |
| `setResizedByUser`, `isResizedByUser` | Отмечает и проверяет, что ширину колонки задал пользователь перетаскиванием. Компонент `main.ui.grid` ставит признак по настройкам пользователя |
| `setShowname`, `isShowname` | Задает и проверяет, выводить ли название колонки в заголовке. По умолчанию — `true` |
| `setCssClassName`, `getCssClassName` | Задает и возвращает CSS-класс колонки. Ключ конструктора — `class` |
| `setCssColorValue`, `getCssColorValue` | Задает и возвращает цвет фона ячеек в формате CSS. Если значение не начинается с `#`, `rgb` или `hsl`, метод выбрасывает исключение `Bitrix\Main\ArgumentException` |
| `setCssColorClassName`, `getCssColorClassName` | Задает и возвращает CSS-класс цвета ячеек. Значения — константы класса `Bitrix\Main\Grid\Column\Color` |
| `isValidCssColorValue` | Проверяет, начинается ли строка с `#`, `rgb` или `hsl`. Статический метод |
| `setPreventDefault`, `isPreventDefault` | Задает и проверяет, отменять ли выделение строки при клике по ячейке. По умолчанию — `true` |
| `setSticked`, `isSticked` | Закрепляет колонку при горизонтальной прокрутке и проверяет закрепление. По умолчанию — `false` |
| `setStickedSide`, `getStickedSide` | Задает и возвращает сторону закрепления — `left` или `right`. Метод записывает любое значение, кроме `right`, как `left` |
| `setStickedRight`, `isStickedRight` | Закрепляет колонку справа. Значение `true` включает закрепление и сторону `right`, `false` выключает закрепление и возвращает сторону `left`. Метод `isStickedRight` проверяет, что колонка закреплена справа |
| `setShift`, `isShift` | Задает и проверяет отступ содержимого ячейки по уровню вложенности строки. Компонент учитывает признак, только если включен параметр `ENABLE_COLLAPSIBLE_ROWS`. По умолчанию — `false` |
| `setSection`, `getSection` | Задает и возвращает идентификатор раздела заголовков. Ключ конструктора — `section_id` |
| `setFirstOrder`, `getFirstOrder` | Задает и возвращает направление первой сортировки по колонке. По умолчанию — `asc`. Метод записывает любое значение, кроме `asc`, как `desc` |
| `setSortState`, `getSortState` | Задает и возвращает текущее направление сортировки. Метод записывает любое значение, кроме `asc`, как `desc`. По умолчанию — `null` |
| `setSortUrl`, `getSortUrl` | Задает и возвращает адрес ссылки сортировки. По умолчанию — `null` |
| `getSortOrder` | Возвращает `desc`, если текущее направление сортировки `desc`. Иначе возвращает `asc` |
| `getNextSortOrder` | Возвращает направление следующей сортировки: противоположное текущему или результат `getFirstOrder`, если сортировки нет |
| `setSortIndex`, `getSortIndex` | Задает и возвращает порядковый номер колонки в списке колонок. По умолчанию — `0` |
| `setShown`, `isShown` | Задает и проверяет, показана ли колонка. Если видимость не задали, `isShown` возвращает результат [isDefault](is-default.md) |
| `setIcon`, `getIcon` | Задает и возвращает иконку заголовка — объект [Grid\Column\UI\Icon](../ui/icon/index.md) или `null` |
| `setHint`, `getHint` | Задает и возвращает подсказку заголовка — объект [Grid\Column\UI\Hint](../ui/hint/index.md) или `null` |
| `getLayout` | Возвращает объект [Grid\Column\UI\Layout](../ui/layout/index.md) с атрибутами разметки заголовка и ячеек. Создает объект при первом вызове |

## Примеры

**Пример.** Код создает колонку цепочкой сеттеров и выводит ее свойства:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column =
    (new Column('PRICE'))
        ->setType(Type::FLOAT)
        ->setName('Price')
        ->setSort('PRICE')
        ->setDefault(true)
        ->setEditable(true)
;

echo $column->getId() . ': ' . $column->getName() . PHP_EOL;
echo 'type: ' . $column->getType() . PHP_EOL;
echo 'editor: ' . $column->getEditable()->getType() . PHP_EOL;
echo 'select: ' . implode(', ', $column->getSelect());
```

Код выведет:

```text
PRICE: Price
type: double
editor: NUMBER
select: PRICE
```

## Смотрите также

- [Grid\Column\Editable\Config](../editable/config/index.md)
- [Grid\Column\DataProvider](../data-provider/index.md)
- [Grid\Column\Columns](../columns/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
