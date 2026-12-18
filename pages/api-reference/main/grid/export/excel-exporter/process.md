---
title: Выгрузить грид в Excel ExcelExporter::process
description: Метод Grid\Export\ExcelExporter::process сбрасывает вывод страницы, выводит грид шаблоном excel компонента main.ui.grid, отдает файл .xls и завершает скрипт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExcelExporter::process` отдает грид браузеру файлом Excel и завершает скрипт. Вызовите его, если метод [isExportRequest](is-export-request.md) вернул `true`.

Сигнатура метода в классе `Bitrix\Main\Grid\Export\ExcelExporter`:

```php
public function process(Grid $grid, string $fileName = 'export'): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| grid\* | `Bitrix\Main\Grid\Grid` | Задает [грид](../../grid/index.md) с колонками и строками для выгрузки |
| fileName | `string` | Задает имя файла без расширения. Метод добавляет к нему `.xls`. По умолчанию — `export` |

## Возвращаемое значение

Метод ничего не возвращает и завершает скрипт вызовом `die()`. Код после вызова не выполняется.

## Особенности

Метод выполняет шаги в таком порядке:

1. Сбрасывает буфер вывода страницы методом `$APPLICATION->RestartBuffer()`. Вывод до вызова в файл не попадает.
2. Переключает настройки грида в режим Excel методом [Settings::setMode](../../settings/set-mode.md).
3. Получает параметры компонента методом [ComponentParams::get](../../component/component-params/get.md) и подключает компонент `main.ui.grid` с шаблоном `excel`. Шаблон выводит видимые колонки и строки грида HTML-таблицей.
4. Отправляет заголовки `Content-Type: application/vnd.ms-excel` и `Content-Disposition: filename="<имя файла>.xls"`, выводит таблицу и завершает скрипт.

Метод переключает режим поздно. Грид получает колонки от провайдеров один раз и запоминает их. Если это уже произошло, например при вызове [getOrmParams](../../grid/get-orm-params.md), провайдеры колонок не учтут режим Excel. Чтобы провайдеры и сборщики выбирали колонки и вид значений по режиму, переключите режим до создания грида. Подробнее — в разделе [Как подключить выгрузку](index.md#export-flow).

В файл попадают только строки, которые код передал в метод [setRawRows](../../grid/set-raw-rows.md). Если код выбрал строки с ограничением постраничной навигации, файл получит только текущую страницу.

Метод не проверяет права пользователя. Проверьте право на просмотр данных до вызова.

Шаблон `excel` экранирует названия колонок, а значения ячеек выводит как есть. Строки из данных экранируйте сборщиком колонок, например `StringFieldAssembler`, как в примере ниже.

Параметры из метода `ComponentParams::get` включают режим AJAX компонента, поэтому компонент оборачивает документ в блок `<div id="comp_...">`.

## Примеры

{% note warning "" %}

Метод завершает скрипт. Запускайте пример из консоли или на отдельной тестовой странице. В браузере страница отдаст файл `units.xls` вместо своего содержимого.

{% endnote %}

**Пример.** Код выгружает две строки грида из двух колонок в файл `units.xls`:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Export\ExcelExporter;
use Bitrix\Main\Grid\Grid;
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;
use Bitrix\Main\Grid\Row\Assembler\OnlyFieldsRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => ['name' => 'ID', 'default' => true],
            'TITLE' => ['name' => 'Title', 'default' => true],
        ]);
    }
}

final class DemoUnitGrid extends Grid
{
    protected function createColumns(): Columns
    {
        return new Columns(new DemoUnitColumnsProvider($this->getSettings()));
    }

    protected function createRows(): Rows
    {
        return new Rows(
            new OnlyFieldsRowAssembler(
                $this->getVisibleColumnsIds(),
                new StringFieldAssembler(['TITLE'])
            )
        );
    }
}

$grid = new DemoUnitGrid(new Settings(['ID' => 'demo_units_grid']));
$grid->setRawRows([
    ['ID' => 1, 'TITLE' => 'North & West'],
    ['ID' => 2, 'TITLE' => 'South'],
]);

echo 'Before export';

(new ExcelExporter())->process($grid, 'units');

echo 'After export';
```

Код выведет HTML-документ с таблицей. Фрагмент вывода без отступов:

```text
<table border="1">
<!-- columns -->
<tr>
<th>ID</th>
<th>Title</th>
</tr>
<!-- rows -->
<tr>
<td>1</td>
<td>North &amp; West</td>
</tr>
<tr>
<td>2</td>
<td>South</td>
</tr>
</table>
```

Строк `Before export` и `After export` в выводе нет. Метод удалил первую строку при сбросе буфера, а до второй скрипт не дошел. В консоли PHP не отправляет заголовки, поэтому файл не скачивается, а скрипт выводит таблицу на экран.

## Смотрите также

- [ExcelExporter::isExportRequest](is-export-request.md)
- [Settings::setMode](../../settings/set-mode.md)
- [Grid::setRawRows](../../grid/set-raw-rows.md)
- [ComponentParams::get](../../component/component-params/get.md)
