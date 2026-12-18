---
title: Grid\Export\ExcelExporter — выгрузка грида в Excel
description: Класс Bitrix\Main\Grid\Export\ExcelExporter выгружает грид в файл Excel — проверяет запрос на выгрузку, создает кнопку со ссылкой и отдает файл браузеру.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Export`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ExcelExporter` выгружает грид в файл Excel. Кнопка выгрузки ведет на ту же страницу с параметром `mode=excel`. Страница проверяет этот параметр и вместо обычного вывода отдает файл.

Файл с расширением `.xls` содержит HTML-таблицу. Ее строит шаблон `excel` компонента `main.ui.grid`. В файл попадают видимые колонки грида и строки, которые код страницы передал в грид.

Например, компоненты `catalog.product.grid` и `intranet.user.list` выгружают списки этим классом. Класс финальный (`final`) — наследовать его нельзя.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [isExportRequest](is-export-request.md) | Проверяет, запросил ли пользователь выгрузку в Excel | |
| [getControl](get-control.md) | Создает кнопку со ссылкой на выгрузку текущей страницы | |
| [process](process.md) | Отдает грид браузеру файлом Excel и завершает скрипт | |

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `REQUEST_PARAM_NAME` | `mode` | Задает имя параметра запроса, который включает выгрузку |
| `REQUEST_PARAM_VALUE` | `excel` | Задает значение параметра, при котором страница отдает файл |

## Как подключить выгрузку {#export-flow}

Выполните шаги в таком порядке:

1. Проверьте запрос методом [isExportRequest](is-export-request.md).
2. Если пользователь запросил выгрузку, переключите настройки грида в режим Excel методом [Settings::setMode](../../settings/set-mode.md) до создания грида. Так провайдеры колонок и сборщики колонок узнают режим, когда грид создает колонки и строки.
3. Выберите строки без ограничения постраничной навигации и передайте их в метод [setRawRows](../../grid/set-raw-rows.md).
4. Вызовите метод [process](process.md). Метод отдает файл и завершает скрипт.
5. При обычном выводе добавьте на страницу кнопку из метода [getControl](get-control.md).

**Пример.** Классы `DemoUnitGrid` и `DemoUnitTable` — наследник [Grid](../../grid/index.md) и ORM-класс с данными грида. Код страницы выгружает грид в файл, если пользователь нажал кнопку, а в остальных случаях выводит грид с кнопкой:

```php
use Bitrix\Main\Grid\Component\ComponentParams;
use Bitrix\Main\Grid\Export\ExcelExporter;
use Bitrix\Main\Grid\Settings;

$exporter = new ExcelExporter();
$isExport = $exporter->isExportRequest();

$settings = new Settings(['ID' => 'demo_units_grid']);
if ($isExport)
{
    $settings->setMode(Settings::MODE_EXCEL);
}

$grid = new DemoUnitGrid($settings);
$grid->processRequest();

$params = $grid->getOrmParams();
if ($isExport)
{
    unset($params['limit'], $params['offset']);
}
else
{
    $grid->getPagination()?->setRecordCount(
        DemoUnitTable::getCount($grid->getOrmFilter() ?? [])
    );
}

$grid->setRawRows(DemoUnitTable::getList($params));

if ($isExport)
{
    $exporter->process($grid, 'units');
}

echo $exporter->getControl()->render();

$APPLICATION->IncludeComponent(
    'bitrix:main.ui.grid',
    '',
    ComponentParams::get($grid)
);
```

Метод [getOrmParams](../../grid/get-orm-params.md) добавляет ключи `limit` и `offset`, если у грида есть постраничная навигация. Код удаляет их при выгрузке, чтобы в файл попали все строки, а не только текущая страница.

## Смотрите также

- [Grid\Settings](../../settings/index.md)
- [Grid\Grid](../../grid/index.md)
- [ComponentParams::get](../../component/component-params/get.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
