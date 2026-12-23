---
title: Проверить признак счетчика с левым выравниванием Layout::isHasLeftAlignedCounter
description: Метод Grid\Column\UI\Layout::isHasLeftAlignedCounter сообщает, отмечена ли колонка как колонка счетчика с левым выравниванием.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Layout::isHasLeftAlignedCounter` возвращает признак счетчика с левым выравниванием. Компонент `main.ui.grid` проверяет признак, когда собирает ячейки строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function isHasLeftAlignedCounter(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если признак включен методом [setHasLeftAlignedCounter](set-has-left-aligned-counter.md). Иначе возвращает `false`.

## Особенности

Ячейки колонки с включенным признаком получают класс `main-grid-cell-counter-left-aligned` и выравнивание счетчика влево, если в строке у колонки нет своего счетчика.

## Примеры

**Пример.** Код выводит признак до и после включения:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', ['name' => 'Цена']);

var_dump($column->getLayout()->isHasLeftAlignedCounter());

$column->getLayout()->setHasLeftAlignedCounter(true);

var_dump($column->getLayout()->isHasLeftAlignedCounter());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Layout::setHasLeftAlignedCounter](set-has-left-aligned-counter.md)
- [Layout::getCellAttributes](get-cell-attributes.md)
