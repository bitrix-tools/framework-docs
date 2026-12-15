---
title: Подготовить строки к выводу Rows::prepareRows
description: Метод Grid\Row\Rows::prepareRows превращает исходные данные в строки грида с идентификатором, значениями колонок и меню действий.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rows::prepareRows` готовит строки для параметра `ROWS` компонента `main.ui.grid`. Сначала метод собирает для каждой строки идентификатор, данные и меню, затем передает все строки сборщику строк [RowAssembler](../row-assembler/prepare-rows.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Rows`:

```php
public function prepareRows(iterable $rawRows): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawRows\* | `iterable` | Задает исходные данные. Каждый элемент — массив значений одной строки с именами полей в ключах |

## Возвращаемое значение

Метод возвращает массив строк, ключи — номера от нуля. Ключи одной строки:

#|
|| Ключ | Описание ||
|| data<br>`array` | Содержит исходные данные строки ||
|| id<br>`mixed` | Содержит значение поля `ID`. Если поля нет или оно равно `null`, строка не содержит этот ключ ||
|| actions<br>`array` | Содержит пункты меню строки. Ключ есть, только если в конструктор передали провайдеры действий ||
|| columns<br>`array` | Содержит подготовленные значения колонок. Сборщики колонок [FieldAssembler](../field-assembler/index.md) добавляют этот ключ ||
|#

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Элемент `rawRows` — не массив, например объект |

## Особенности

Метод объединяет пункты меню провайдеров оператором `+`, а провайдеры нумеруют пункты от нуля. Если провайдеров несколько, пункты второго провайдера с теми же номерами теряются. Чтобы сохранить все пункты, верните действия из одного провайдера.

## Примеры

**Пример.** Сборщик колонок выделяет название жирным шрифтом. Код выводит подготовленную строку:

```php
<?php
use Bitrix\Main\Grid\Row\FieldAssembler;
use Bitrix\Main\Grid\Row\RowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\Text\HtmlFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoTitleAssembler extends FieldAssembler
{
    protected function prepareColumn($value): string
    {
        return '<b>' . HtmlFilter::encode((string)$value) . '</b>';
    }
}

final class DemoUnitRowAssembler extends RowAssembler
{
    protected function prepareFieldAssemblers(): array
    {
        return [
            new DemoTitleAssembler(['TITLE']),
        ];
    }
}

$rows = new Rows(new DemoUnitRowAssembler(['ID', 'TITLE']));

$result = $rows->prepareRows([
    ['ID' => 5, 'TITLE' => 'North & Co'],
]);

echo 'id: ' . $result[0]['id'] . PHP_EOL;
echo 'data: ' . $result[0]['data']['TITLE'] . PHP_EOL;
echo 'columns: ' . $result[0]['columns']['TITLE'];
```

Код выведет строки `id: 5`, `data: North & Co` и `columns: <b>North &amp; Co</b>`.

## Смотрите также

- [RowAssembler::prepareRows](../row-assembler/prepare-rows.md)
- [Action::getControl](../action/action/get-control.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
