---
title: Создать копию сборщика для других колонок FieldAssembler::clone
description: Метод Grid\Row\FieldAssembler::clone создает копию сборщика колонок грида с другим набором колонок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FieldAssembler::clone` создает копию сборщика для другого набора колонок. Набор колонок готового объекта изменить нельзя, поэтому нужна копия. Сборщик строк [RowAssembler](../row-assembler/prepare-rows.md) вызывает метод, когда часть колонок скрыта.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\FieldAssembler`:

```php
public function clone(array $columnIds): FieldAssembler
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnIds\* | `array` | Задает идентификаторы колонок для копии. Метод не сверяет их с колонками исходного сборщика |

## Возвращаемое значение

Метод возвращает новый объект того же класса. Метод не меняет исходный объект.

## Особенности

Метод копирует объект оператором `clone` и не вызывает конструктор. Копия получает остальные свойства от исходного объекта. Если в свойстве лежит объект, оба сборщика используют один и тот же объект.

## Примеры

**Пример.** Код создает копию сборщика для одной колонки и сравнивает наборы:

```php
<?php
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$assembler = new StringFieldAssembler(['TITLE', 'NOTE']);
$copy = $assembler->clone(['TITLE']);

echo implode(', ', $assembler->getColumnIds()) . PHP_EOL;
echo implode(', ', $copy->getColumnIds());
```

Код выведет `TITLE, NOTE`, затем `TITLE`.

## Смотрите также

- [FieldAssembler::getColumnIds](get-column-ids.md)
- [RowAssembler::prepareRows](../row-assembler/prepare-rows.md)
