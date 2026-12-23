---
title: Создать объект разметки Layout::__construct
description: Конструктор Grid\Column\UI\Layout связывает объект разметки с колонкой грида, свойства которой он читает при выводе атрибутов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Layout::__construct` создает объект разметки для колонки. В гриде объект создает метод `getLayout` трейта `Bitrix\Main\Grid\Column\UI\ColumnFields`, а конструктор вызывается внутри этого метода.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function __construct(Column $column)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| column\* | `Bitrix\Main\Grid\Column\Column` | Колонка, свойства которой объект читает при выводе атрибутов |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

Объект, созданный конструктором отдельно, грид не использует. Заголовок выводит объект, который вернул метод `getLayout`. Объект хранит ссылку на колонку и читает ее свойства при каждом вызове методов атрибутов.

## Примеры

**Пример.** Код создает объект разметки напрямую и выводит его признаки:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\UI\Layout;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', ['name' => 'Цена', 'sort' => 'PRICE']);
$layout = new Layout($column);

var_dump($layout->isSortable());
var_dump($layout->isHasLeftAlignedCounter());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Grid\Column\Column](../../column/index.md)
- [Layout::getCellAttributes](get-cell-attributes.md)
