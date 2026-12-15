---
title: Grid\Row\RowAssembler — сборщик строк грида
description: Абстрактный класс Bitrix\Main\Grid\Row\RowAssembler — основа для сборщика, который готовит значения видимых колонок грида к выводу.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `RowAssembler` готовит строки грида к выводу. Он не меняет значения сам, а передает строки сборщикам колонок — наследникам [FieldAssembler](../field-assembler/index.md). Каждый сборщик колонок отвечает за одну или несколько колонок.

Чтобы собрать строки своего грида, создайте наследника и верните сборщики колонок из метода `prepareFieldAssemblers`. Объект наследника передайте в конструктор коллекции [Rows](../rows/index.md).

В пространстве имен `Bitrix\Main\Grid\Row\Assembler` есть готовые классы. Класс `EmptyRowAssembler` возвращает строки без изменений. Класс `OnlyFieldsRowAssembler` принимает сборщики колонок в конструкторе, поэтому своего наследника создавать не нужно.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [prepareRows](prepare-rows.md) | Готовит строки к выводу | |

## Как создать наследника

Конструктор `__construct(array $visibleColumnIds)` принимает идентификаторы видимых колонок. Метод `getVisibleColumnsIds` наследника [Grid](../../grid/index.md) возвращает эти идентификаторы.

Защищенные методы для наследника:

| Метод | Описание |
| --- | --- |
| `prepareFieldAssemblers(): array` | Возвращает массив сборщиков колонок. Метод абстрактный, его нужно реализовать. Класс вызывает его один раз и запоминает результат |
| `getVisibleColumnIds(): array` | Возвращает идентификаторы видимых колонок из конструктора. Наследник не может переопределить метод |

{% note warning "" %}

Если для видимой колонки нет сборщика, компонент `main.ui.grid` выводит ее исходное значение из `data` и не экранирует HTML. Для колонок с текстом от пользователей добавьте сборщик, например `Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler`.

{% endnote %}

## Примеры

**Пример.** Сборщик строк экранирует название и выводит количество целым числом:

```php
<?php
use Bitrix\Main\Grid\Row\Assembler\Field\NumberFieldAssembler;
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\RowAssembler;
use Bitrix\Main\Grid\Row\Rows;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitRowAssembler extends RowAssembler
{
    protected function prepareFieldAssemblers(): array
    {
        return [
            new StringFieldAssembler(['TITLE']),
            new NumberFieldAssembler(false, ['QUANTITY']),
        ];
    }
}

$rows = new Rows(new DemoUnitRowAssembler(['TITLE', 'QUANTITY']));

$result = $rows->prepareRows([
    ['ID' => 5, 'TITLE' => '<i>North</i>', 'QUANTITY' => '12.00'],
]);

foreach ($result[0]['columns'] as $id => $value)
{
    echo $id . ': ' . $value . PHP_EOL;
}
```

Код выведет строки `TITLE: &lt;i&gt;North&lt;/i&gt;` и `QUANTITY: 12`.

## Смотрите также

- [Grid\Row\FieldAssembler](../field-assembler/index.md)
- [Grid\Row\Rows](../rows/index.md)
- [Grid\Grid](../../grid/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
