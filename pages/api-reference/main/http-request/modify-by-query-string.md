---
title: Добавить параметры из строки запроса HttpRequest::modifyByQueryString
description: Метод HttpRequest::modifyByQueryString разбирает строку вида unit=kg&page=2 и добавляет новые параметры в GET запроса, существующие не заменяет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::modifyByQueryString` разбирает строку параметров вида `unit=kg&page=2` и добавляет параметры в GET запроса и в общий массив метода `get`.

Ядро вызывает метод, когда `urlrewrite.php` добавляет параметры из правила. Метод вызывают также `HttpContext::rewriteUri` и `HttpContext::transferUri`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function modifyByQueryString($queryString)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryString\* | `string` | Задает строку параметров без начального `?`, например `unit=kg&page=2`. Метод разбирает строку функцией `parse_str`. Если строка пустая, метод не меняет запрос |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод добавляет только параметры с новыми именами. Метод сравнивает имя с параметрами GET для [getQuery](get-query.md) и с общим массивом GET и POST для `get`. Поэтому если параметр пришел только в POST, метод `getQuery` вернет значение из новой строки, а метод `get` — прежнее значение из POST.

Метод не обновляет исходные значения для `getRaw` и не применяет фильтры к новым параметрам.

Метод меняет только объект запроса, массивы `$_GET` и `$_REQUEST` остаются прежними.

## Примеры

**Пример.** Код имитирует адрес страницы с параметрами. Параметр `unit` уже есть в запросе, поэтому его значение не меняется:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server([]), ['unit' => 'kg'], [], [], []);
$request->modifyByQueryString('unit=g&page=2');

echo $request->getQuery('unit') . ' ' . $request->getQuery('page') . ' ' . $request->get('page');
```

Код выведет `kg 2 2`.

**Пример.** Код добавляет параметры в текущий запрос. Так в консольном скрипте проверяют код, который читает адрес, например постраничную навигацию:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();
$request->modifyByQueryString('nav-units=page-3');

echo $request->getQuery('nav-units');
```

При запуске из консоли код выведет `page-3`.

## Смотрите также

- [HttpRequest::getQuery](get-query.md)
- [HttpRequest::getQueryList](get-query-list.md)
- [PageNavigation](../ui/page-navigation/index.md)
