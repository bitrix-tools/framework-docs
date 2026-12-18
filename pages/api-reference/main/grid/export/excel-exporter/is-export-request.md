---
title: Проверить запрос на выгрузку ExcelExporter::isExportRequest
description: Метод Grid\Export\ExcelExporter::isExportRequest проверяет, есть ли в запросе параметр mode со значением excel.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExcelExporter::isExportRequest` проверяет, запросил ли пользователь выгрузку грида в Excel. Вызовите его до создания грида, чтобы заранее переключить настройки в режим Excel.

Сигнатура метода в классе `Bitrix\Main\Grid\Export\ExcelExporter`:

```php
public function isExportRequest(?HttpRequest $request = null): bool
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| request | `?Bitrix\Main\HttpRequest` | Задает [HTTP-запрос](../../../http-request/index.md) для проверки. По умолчанию — текущий запрос приложения |

## Возвращаемое значение

Метод возвращает `true`, если параметр `mode` в запросе равен строке `excel`, иначе — `false`.

## Особенности

- Метод ищет параметр и в GET, и в POST. Если параметр есть и в GET, и в POST, метод проверяет значение из POST.
- Метод строго сравнивает значение с учетом регистра. Для `mode=EXCEL` метод возвращает `false`.
- Константы `ExcelExporter::REQUEST_PARAM_NAME` и `ExcelExporter::REQUEST_PARAM_VALUE` задают имя и значение параметра.

## Примеры

**Пример.** Код проверяет два подставных запроса — с параметром `mode=excel` в POST и без него:

```php
<?php
use Bitrix\Main\Grid\Export\ExcelExporter;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$exporter = new ExcelExporter();

$exportRequest = new HttpRequest(
    new Server(['REQUEST_URI' => '/units/']),
    [],
    ['mode' => 'excel'],
    [],
    []
);
$pageRequest = new HttpRequest(
    new Server(['REQUEST_URI' => '/units/?page=2']),
    ['page' => '2'],
    [],
    [],
    []
);

var_dump($exporter->isExportRequest($exportRequest));
var_dump($exporter->isExportRequest($pageRequest));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [ExcelExporter::process](process.md)
- [ExcelExporter::getControl](get-control.md)
- [Settings::setMode](../../settings/set-mode.md)
