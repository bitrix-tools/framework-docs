---
title: Получить атрибуты ячейки заголовка Layout::getCellAttributes
description: Метод Grid\Column\UI\Layout::getCellAttributes возвращает атрибуты HTML для ячейки заголовка колонки, включая ширину, цвет, направление сортировки и настройку редактирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Layout::getCellAttributes` собирает атрибуты HTML для ячейки заголовка колонки. Компонент `main.ui.grid` выводит их на элементе `th`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function getCellAttributes(): Attributes
```

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Html\Attributes`. Значения атрибутов метод вычисляет по свойствам колонки в момент вызова.

| Атрибут | Значение | Когда задается |
| --- | --- | --- |
| `scope` | `col` | Всегда |
| `title` | Результат метода [getTitle](../../column/index.md#view) | Значение не пустое. Проверка `!empty`, поэтому строка `'0'` атрибут не получает |
| `class` | Результат метода `getCssColorClassName` | Задан CSS-класс цвета колонки |
| `style` | Ширина и цвет фона колонки | Задана ширина или CSS-значение цвета |
| `aria-sort` | `ascending`, `descending` или `none` | Метод [isSortable](is-sortable.md) возвращает `true` |
| `data-name` | Идентификатор колонки | Всегда |
| `data-sort-by` | Поле сортировки колонки | Всегда. Значение может быть `null` |
| `data-sort-url` | Адрес ссылки сортировки | Всегда. Значение может быть `null` |
| `data-sort-order` | Следующее направление сортировки | Всегда |
| `data-edit` | Массив [Config::toArray](../../editable/config/to-array.md) или `false` | Всегда |

Значение атрибута `style` собирается из трех частей. Ширина записывается как `width:Npx;`. Если ширину задал пользователь перетаскиванием, к ней добавляются `min-width` и `max-width` с тем же значением. Цвет фона из метода `getCssColorValue` записывается как `background-color:`.

Значение `aria-sort` вычисляется по текущему направлению сортировки. Направление `asc` дает `ascending`, `desc` дает `descending`, отсутствие направления дает `none`.

Атрибут `data-sort-order` содержит следующее направление сортировки, а не текущее. Его значение метод берет из `getNextSortOrder`.

## Особенности

Когда у колонки нет настройки редактирования, значение атрибута `data-edit` равно `false`. Когда настройка есть, метод передает массив метода [Config::toArray](../../editable/config/to-array.md).

Объект [Attributes](../../../../html/attributes/index.md) при выводе строкой пропускает атрибуты со значением `null`, массив в атрибуте `data-*` выводит в скобках как JSON, логическое значение выводит как `true` или `false`. Отдельные значения читайте методом `get`.

## Примеры

**Пример.** Код собирает атрибуты колонки с шириной, цветом, сортировкой и подсказкой заголовка:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', [
    'name' => 'Цена',
    'title' => 'Цена с НДС',
    'sort' => 'PRICE',
    'width' => 200,
    'color' => '#ff0000',
]);
$column->setResizedByUser(true);
$column->setSortState('desc');
$column->setSortUrl('/demo/list/?sort=PRICE');

$attributes = $column->getLayout()->getCellAttributes();

var_dump($attributes->get('scope'));
var_dump($attributes->get('title'));
var_dump($attributes->get('class'));
var_dump($attributes->get('style'));
var_dump($attributes->get('aria-sort'));
var_dump($attributes->get('data-name'));
var_dump($attributes->get('data-sort-by'));
var_dump($attributes->get('data-sort-url'));
var_dump($attributes->get('data-sort-order'));
var_dump($attributes->get('data-edit'));
```

Код выведет:

```text
string(3) "col"
string(18) "Цена с НДС"
NULL
string(72) "width:200px; min-width:200px; max-width:200px; background-color:#ff0000;"
string(10) "descending"
string(5) "PRICE"
string(5) "PRICE"
string(22) "/demo/list/?sort=PRICE"
string(3) "asc"
bool(false)
```

## Смотрите также

- [getContainerAttributes](get-container-attributes.md)
- [isSortable](is-sortable.md)
- [Grid\Column\Editable\Config](../../editable/config/index.md)
