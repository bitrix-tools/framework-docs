---
title: Grid\Context — тип запроса грида
description: Класс Bitrix\Main\Grid\Context проверяет, отправил ли текущий запрос грид main.ui.grid, и определяет, какое действие грид запросил.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Context` определяет, отправил ли текущий запрос грид `main.ui.grid`. Грид обновляет таблицу AJAX-запросами к той же странице. Код страницы проверяет запрос методами класса и решает, что вернуть, — всю страницу, JSON с сообщениями или обновленную таблицу.

Методы класса статические и читают текущий запрос приложения — тот же объект, что возвращает [Context::getRequest](../../context/get-request.md). Не путайте класс с `Bitrix\Main\Context` — контекстом приложения.

Грид добавляет к адресу каждого AJAX-запроса параметры `internal=true`, `grid_id` и `grid_action`. Методы класса проверяют эти параметры. Параметр `grid_action` равен:

- `showpage`, когда грид перезагружает таблицу, например после сохранения строк или смены размера страницы,
- `validate`, когда грид проверяет отредактированные строки перед сохранением,
- `sort`, `pagination`, `more` — при сортировке, переходе по страницам и загрузке следующей страницы.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [isInternalRequest](is-internal-request.md) | Проверяет, что запрос отправил грид | |
| [isValidateRequest](is-validate-request.md) | Проверяет, что грид запросил проверку отредактированных строк | |
| [isShowpageRequest](is-showpage-request.md) | Проверяет, что грид запросил перезагрузку таблицы | |

## Наследование {#extend}

Класс не финальный. Защищенный статический метод `getRequest()` возвращает текущий запрос приложения. Методы класса вызывают его через `self::`, поэтому не используют метод `getRequest`, переопределенный в наследнике. Методы `isValidateRequest` и `isShowpageRequest` вызывают `isInternalRequest` через `static::`, поэтому учитывают его переопределение в наследнике.

## Примеры

**Пример.** Код проверяет текущий запрос, затем добавляет в него параметры, которые грид передает при перезагрузке таблицы. Из консоли скрипт получает пустой запрос, поэтому сначала все три метода возвращают `false`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Grid\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function demoPrintGridRequest(): void
{
    echo var_export(Context::isInternalRequest(), true) . ', '
        . var_export(Context::isValidateRequest(), true) . ', '
        . var_export(Context::isShowpageRequest(), true) . PHP_EOL;
}

demoPrintGridRequest();

Application::getInstance()->getContext()->getRequest()->modifyByQueryString(
    'internal=true&grid_id=demo_units_grid&grid_action=showpage'
);

demoPrintGridRequest();
```

Код выведет строки `false, false, false` и `true, false, true`.

Метод [modifyByQueryString](../../http-request/modify-by-query-string.md) не заменяет параметры, которые уже есть в запросе. Если открыть пример в браузере с параметрами грида в адресе, вторая строка выведет результат для параметров из адреса.

## Смотрите также

- [Context::getRequest](../../context/get-request.md)
- [Grid\Grid](../grid/index.md)
- [Грид main.ui.grid](../../../../ui/main-ui-grid.md)
