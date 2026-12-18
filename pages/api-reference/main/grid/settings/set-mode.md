---
title: Задать режим вывода Settings::setMode
description: Метод Grid\Settings::setMode меняет режим вывода грида — HTML для страницы или Excel для экспорта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Settings::setMode` меняет режим вывода грида. Класс [Bitrix\Main\Grid\Export\ExcelExporter](../export/excel-exporter/index.md) вызывает его с `Settings::MODE_EXCEL`, перед тем как вывести грид в файл.

Сигнатура метода в классе `Bitrix\Main\Grid\Settings`:

```php
public function setMode(string $mode): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mode\* | `string` | Задает режим. Передайте константу `Settings::MODE_HTML` или `Settings::MODE_EXCEL` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет значение. Если передать другую строку, методы [isHtmlMode](is-html-mode.md) и [isExcelMode](is-excel-mode.md) вернут `false`.

Грид создает колонки и строки один раз и запоминает их. Если состав колонок или их вид зависит от режима, меняйте режим до того, как грид обратится к колонкам. К ним обращаются, например, методы [getColumns](../grid/get-columns.md) и [getOrmParams](../grid/get-orm-params.md).

## Примеры

**Пример.** Код переключает настройки в режим Excel и проверяет режим до и после вызова:

```php
<?php
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings(['ID' => 'demo_units_grid']);

var_dump($settings->isExcelMode());

$settings->setMode(Settings::MODE_EXCEL);

var_dump($settings->isExcelMode());
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [Settings::isHtmlMode](is-html-mode.md)
- [Settings::isExcelMode](is-excel-mode.md)
