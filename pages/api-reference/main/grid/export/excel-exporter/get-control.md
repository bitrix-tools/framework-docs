---
title: Создать кнопку выгрузки ExcelExporter::getControl
description: Метод Grid\Export\ExcelExporter::getControl создает кнопку Excel со ссылкой на текущую страницу с параметрами mode=excel и ncc=1.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExcelExporter::getControl` создает кнопку выгрузки грида в Excel. Ссылка кнопки ведет на текущую страницу с параметром `mode=excel`. По этому параметру страница отдает файл методом [process](process.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Export\ExcelExporter`:

```php
public function getControl(?HttpRequest $request = null): BaseButton
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| request | `?Bitrix\Main\HttpRequest` | Задает [HTTP-запрос](../../../http-request/index.md), из которого метод берет адрес страницы. По умолчанию — текущий запрос приложения |

## Возвращаемое значение

Метод возвращает объект кнопки `Bitrix\UI\Buttons\BaseButton` из модуля `ui`. Текст кнопки зависит от языка. Для русского и английского языков текст — `Excel`.

Чтобы вывести кнопку, вызовите метод `render` объекта кнопки. Если нужна только ссылка, например для пункта меню, вызовите метод `getLink`.

## Особенности

- Метод берет адрес методом `getRequestUri` запроса, сохраняет его параметры и добавляет параметры `mode=excel` и `ncc=1`. Параметр `ncc=1` отключает композитный режим для этого запроса.
- Если в адресе уже есть параметр `mode` или `ncc`, метод заменяет его значение.
- Метод заново собирает строку запроса. В ней точки в именах параметров меняются на `_`, а скобки массивов кодируются. Например, `?a.b=1&arr[]=x` превращается в `?a_b=1&arr%5B0%5D=x`.

## Примеры

**Пример.** Код создает кнопку для подставного запроса ко второй странице списка и выводит ссылку и текст кнопки:

```php
<?php
use Bitrix\Main\Grid\Export\ExcelExporter;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_URI' => '/units/?page=2']),
    ['page' => '2'],
    [],
    [],
    []
);

$button = (new ExcelExporter())->getControl($request);

echo $button->getLink() . PHP_EOL;
echo $button->getText();
```

Код выведет строки:

```text
/units/?page=2&mode=excel&ncc=1
Excel
```

## Смотрите также

- [ExcelExporter::isExportRequest](is-export-request.md)
- [ExcelExporter::process](process.md)
