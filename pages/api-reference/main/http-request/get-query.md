---
title: Получить параметр GET HttpRequest::getQuery
description: Метод HttpRequest::getQuery возвращает значение параметра из строки запроса или null, если параметра нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getQuery` возвращает значение параметра из строки запроса, то есть из GET. Параметры POST метод не читает.

Аналог в классическом API — элемент массива `$_GET`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getQuery($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя параметра. Регистр букв учитывается |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку или массив, если имя в адресе задано с квадратными скобками, например `unit[]=kg&unit[]=g`. Если параметра нет, метод возвращает `null`.

## Особенности

Если к запросу применили фильтр методом [addFilter](../request/add-filter.md), метод возвращает отфильтрованное значение. Исходное значение возвращает вызов `getQueryList()->getRaw($name)`.

Метод возвращает и параметры, которые добавил метод [modifyByQueryString](modify-by-query-string.md).

## Примеры

**Пример.** Код читает параметр `unit` из адреса текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();
$unit = $request->getQuery('unit');

echo is_string($unit) && $unit !== '' ? htmlspecialcharsbx($unit) : 'No unit';
```

Для адреса `?unit=kg` код выведет `kg`. При запуске из консоли код выведет `No unit`.

Перед выводом в HTML экранируйте значение, например функцией `htmlspecialcharsbx`.

**Пример.** Код создает запрос с параметром `unit` в GET и в POST и показывает, что метод читает только GET:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    ['unit' => 'kg'],
    ['unit' => 'g'],
    [],
    []
);

echo $request->getQuery('unit') . ' ' . $request->getPost('unit') . ' ' . $request->get('unit');
```

Код выведет `kg g g`. Метод `get` возвращает значение из POST, потому что POST перекрывает GET в общем массиве.

## Смотрите также

- [HttpRequest::getQueryList](get-query-list.md)
- [HttpRequest::getPost](get-post.md)
- [Запрос и ответ](../../../framework/request-response.md)
