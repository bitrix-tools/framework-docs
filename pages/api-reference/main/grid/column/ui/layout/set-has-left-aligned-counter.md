---
title: Задать признак счетчика с левым выравниванием Layout::setHasLeftAlignedCounter
description: Метод Grid\Column\UI\Layout::setHasLeftAlignedCounter задает признак того, что колонка содержит счетчик с левым выравниванием.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Layout::setHasLeftAlignedCounter` задает признак счетчика с левым выравниванием. Компонент `main.ui.grid` ставит признак сам, когда находит в строке грида счетчик с типом `left-aligned`, константа `LEFT_ALIGNED` класса `Bitrix\Main\Grid\Counter\Type`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function setHasLeftAlignedCounter(bool $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Значение `true` отмечает колонку как колонку счетчика с левым выравниванием |

## Возвращаемое значение

Метод возвращает тот же объект `Layout`, поэтому вызовы можно объединять в цепочку.

## Особенности

По умолчанию признак выключен. Признак хранится в объекте разметки, а не в колонке, поэтому его видит только тот объект, у которого вызвали метод.

## Примеры

**Пример.** Код включает признак у объекта разметки колонки:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', ['name' => 'Цена']);
$layout = $column->getLayout();

var_dump($layout->isHasLeftAlignedCounter());

$result = $layout->setHasLeftAlignedCounter(true);

var_dump($result === $layout);
var_dump($layout->isHasLeftAlignedCounter());
```

Код выведет:

```text
bool(false)
bool(true)
bool(true)
```

## Смотрите также

- [Layout::isHasLeftAlignedCounter](is-has-left-aligned-counter.md)
- [setSortable](set-sortable.md)
