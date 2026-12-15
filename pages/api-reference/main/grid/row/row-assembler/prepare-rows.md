---
title: Подготовить строки к выводу RowAssembler::prepareRows
description: Метод Grid\Row\RowAssembler::prepareRows передает строки грида сборщикам колонок и возвращает строки с подготовленными значениями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RowAssembler::prepareRows` передает строки по очереди каждому сборщику колонок и возвращает результат. Коллекция [Rows](../rows/prepare-rows.md) вызывает метод, когда готовит строки грида.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\RowAssembler`:

```php
public function prepareRows(array $rowsList): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rowsList\* | `array` | Задает строки грида. Исходные значения каждой строки лежат в ключе `data` |

## Возвращаемое значение

Метод возвращает массив тех же строк. Сборщики колонок добавляют подготовленные значения в ключ `columns`, а ключ `data` оставляют без изменений, если наследник не задал другое поведение.

## Особенности

- Метод обрабатывает только видимые колонки. Если все колонки сборщика скрыты, метод его не вызывает.
- Если у сборщика скрыта часть колонок, метод создает копию сборщика только с видимыми колонками. Для этого он вызывает метод [clone](../field-assembler/clone.md).
- Если одну колонку готовят два сборщика, в `columns` остается значение последнего.

## Примеры

**Пример.** Сборщик колонок готовит колонки `TITLE` и `NOTE`, но колонка `NOTE` скрыта:

```php
<?php
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\RowAssembler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitRowAssembler extends RowAssembler
{
    protected function prepareFieldAssemblers(): array
    {
        return [
            new StringFieldAssembler(['TITLE', 'NOTE']),
        ];
    }
}

$assembler = new DemoUnitRowAssembler(['ID', 'TITLE']);

$rows = $assembler->prepareRows([
    [
        'id' => 5,
        'data' => ['ID' => 5, 'TITLE' => 'North & Co', 'NOTE' => 'Draft'],
    ],
]);

echo json_encode($rows[0]['columns']);
```

Код выведет `{"TITLE":"North &amp; Co"}`.

## Смотрите также

- [FieldAssembler::prepareRows](../field-assembler/prepare-rows.md)
- [Rows::prepareRows](../rows/prepare-rows.md)
