---
title: Подготовить значения колонок FieldAssembler::prepareRows
description: Метод Grid\Row\FieldAssembler::prepareRows готовит значения колонок сборщика во всех строках грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FieldAssembler::prepareRows` готовит значения своих колонок во всех строках. Сборщик строк [RowAssembler](../row-assembler/prepare-rows.md) вызывает этот метод, когда готовит строки грида.

Переопределите метод в наследнике, если для обработки нужны все строки сразу. Например, так можно загрузить названия для всех строк одним запросом.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\FieldAssembler`:

```php
public function prepareRows(array $rowList): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rowList\* | `array` | Задает строки грида. Исходные значения каждой строки лежат в ключе `data` |

## Возвращаемое значение

Метод возвращает массив строк с прежними ключами. В ключ `columns` каждой строки метод добавляет подготовленные значения своих колонок. Метод не меняет в `columns` значения других колонок.

## Особенности

- Для каждой строки метод вызывает защищенный метод `prepareRow`, а тот для каждой колонки — `prepareColumn`.
- Если в `data` нет значения колонки, `prepareColumn` получает `null`.
- Если у сборщика нет колонок, метод возвращает строки без изменений.

## Примеры

**Пример.** Сборщик собирает идентификаторы владельцев из всех строк, один раз получает их имена и затем вызывает родительский метод:

```php
<?php
use Bitrix\Main\Grid\Row\FieldAssembler;
use Bitrix\Main\Text\HtmlFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoOwnerAssembler extends FieldAssembler
{
    private array $names = [];

    public function prepareRows(array $rowList): array
    {
        $ids = [];
        foreach ($rowList as $row)
        {
            foreach ($this->getColumnIds() as $columnId)
            {
                $ids[] = (int)($row['data'][$columnId] ?? 0);
            }
        }

        $this->names = $this->loadNames(array_unique($ids));

        return parent::prepareRows($rowList);
    }

    protected function prepareColumn($value): string
    {
        return HtmlFilter::encode($this->names[(int)$value] ?? '');
    }

    private function loadNames(array $ids): array
    {
        // в рабочем коде здесь один запрос к базе данных
        $names = [1 => 'Anna', 2 => 'Boris', 3 => 'Clara'];

        return array_intersect_key($names, array_flip($ids));
    }
}

$assembler = new DemoOwnerAssembler(['OWNER_ID']);

$rows = $assembler->prepareRows([
    ['id' => 5, 'data' => ['OWNER_ID' => 2]],
    ['id' => 7, 'data' => ['OWNER_ID' => 1]],
]);

echo implode(', ', array_column(array_column($rows, 'columns'), 'OWNER_ID'));
```

Код выведет `Boris, Anna`.

## Смотрите также

- [FieldAssembler::getColumnIds](get-column-ids.md)
- [RowAssembler::prepareRows](../row-assembler/prepare-rows.md)
