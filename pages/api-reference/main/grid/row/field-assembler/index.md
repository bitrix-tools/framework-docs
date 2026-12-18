---
title: Grid\Row\FieldAssembler — сборщик колонок грида
description: Абстрактный класс Bitrix\Main\Grid\Row\FieldAssembler — основа для сборщика, который готовит к выводу значения указанных колонок грида.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `FieldAssembler` готовит к выводу значения указанных колонок. Например, сборщик экранирует текст, превращает идентификатор в имя или добавляет ссылку.

Чтобы задать вид своей колонки, создайте наследника и переопределите один из его методов. Объект наследника верните из метода `prepareFieldAssemblers` сборщика строк [RowAssembler](../row-assembler/index.md).

Ядро содержит готовые сборщики в пространстве имен `Bitrix\Main\Grid\Row\Assembler\Field`.

| Класс | Описание |
| --- | --- |
| `StringFieldAssembler` | Выводит текст и экранирует HTML |
| `HtmlFieldAssembler` | Выводит значение без экранирования |
| [NumberFieldAssembler](../assembler/field/number-field-assembler/index.md) | Выводит целое или дробное число, может форматировать его по региональным настройкам |
| `UserFieldAssembler` | Выводит имя пользователя по идентификатору |
| `UfFieldAssembler` | Выводит значения пользовательских полей |
| `ListFieldAssembler` | Выводит название вместо значения списка. Класс абстрактный, названия возвращает метод `getNames` наследника |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getColumnIds](get-column-ids.md) | Возвращает идентификаторы колонок сборщика | |
| [clone](clone.md) | Создает копию сборщика для других колонок | |
| [prepareRows](prepare-rows.md) | Готовит значения колонок во всех строках | |

## Какой метод переопределить

Конструктор `__construct(array $columnIds, ?Settings $settings = null)` принимает идентификаторы колонок и настройки грида — объект [Settings](../../settings/index.md). Настройки можно не передавать.

Выберите метод по тому, какие данные нужны для значения ячейки.

| Метод | Когда переопределять |
| --- | --- |
| `prepareColumn($value)` | Достаточно значения самой колонки. Защищенный метод получает значение из `data` или `null` и возвращает содержимое ячейки. По умолчанию возвращает значение без изменений |
| `prepareRow(array $row): array` | Нужны другие поля строки. Защищенный метод получает всю строку и возвращает ее с заполненным ключом `columns` |
| [prepareRows](prepare-rows.md) | Нужны все строки сразу, например чтобы загрузить связанные данные одним запросом |

Защищенный метод `getSettings` возвращает наследнику настройки грида. Если их не передали в конструктор, PHP выбрасывает `TypeError`. Наследник не может переопределить этот метод.

{% note warning "" %}

Компонент `main.ui.grid` выводит содержимое `columns` как HTML. Экранируйте данные пользователей в своем сборщике. Если `prepareColumn` вернет `null`, компонент выведет исходное значение из `data` без экранирования. Для пустой ячейки возвращайте пустую строку.

{% endnote %}

## Примеры

**Пример 1.** Сборщик переопределяет `prepareColumn` и заменяет код состояния названием:

```php
<?php
use Bitrix\Main\Grid\Row\FieldAssembler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoStateAssembler extends FieldAssembler
{
    protected function prepareColumn($value): string
    {
        return $value === 'Y' ? 'Active' : 'Closed';
    }
}

$assembler = new DemoStateAssembler(['ACTIVE']);

$rows = $assembler->prepareRows([
    ['id' => 5, 'data' => ['ACTIVE' => 'Y']],
    ['id' => 7, 'data' => ['ACTIVE' => 'N']],
]);

echo $rows[0]['columns']['ACTIVE'] . ', ' . $rows[1]['columns']['ACTIVE'];
```

Код выведет `Active, Closed`.

**Пример 2.** Сборщик переопределяет `prepareRow`, потому что для ссылки нужны название и идентификатор строки:

```php
<?php
use Bitrix\Main\Grid\Row\FieldAssembler;
use Bitrix\Main\Text\HtmlFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoLinkAssembler extends FieldAssembler
{
    protected function prepareRow(array $row): array
    {
        $row['columns'] ??= [];

        $url = '/units/' . (int)$row['data']['ID'] . '/';

        foreach ($this->getColumnIds() as $columnId)
        {
            $text = HtmlFilter::encode((string)($row['data'][$columnId] ?? ''));
            $row['columns'][$columnId] = '<a href="' . $url . '">' . $text . '</a>';
        }

        return $row;
    }
}

$assembler = new DemoLinkAssembler(['TITLE']);

$rows = $assembler->prepareRows([
    ['id' => 5, 'data' => ['ID' => 5, 'TITLE' => 'North & Co']],
]);

echo $rows[0]['columns']['TITLE'];
```

Код выведет `<a href="/units/5/">North &amp; Co</a>`.

## Смотрите также

- [Grid\Row\RowAssembler](../row-assembler/index.md)
- [Grid\Row\Rows](../rows/index.md)
- [Grid\Settings](../../settings/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
