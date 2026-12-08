---
title: Получить заголовок запроса HttpRequest::getHeader
description: Метод HttpRequest::getHeader возвращает значение заголовка HTTP-запроса по имени без учета регистра или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getHeader` возвращает значение заголовка HTTP-запроса по имени, например `X-Requested-With` или `Content-Type`.

Аналог в классическом API — элемент массива `$_SERVER` с префиксом `HTTP_`, например `$_SERVER['HTTP_X_REQUESTED_WITH']`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getHeader($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя заголовка через дефис, например `X-Unit`. Регистр букв не учитывается |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение заголовка строкой. Если заголовка нет, метод возвращает `null`.

## Особенности

Конструктор собирает заголовки из переменных сервера. Конструктор отбрасывает префикс `HTTP_`, заменяет знаки `_` на `-` и переводит имя в нижний регистр. Так переменная `HTTP_X_UNIT` становится заголовком `x-unit`. Переменные `CONTENT_TYPE` и `CONTENT_LENGTH` становятся заголовками `content-type` и `content-length`.

Метод не находит заголовок по имени в формате переменной сервера, например `X_UNIT` или `HTTP_X_UNIT`. Передавайте имя заголовка через дефис.

Конструктор пропускает заголовок с недопустимым именем или значением, поэтому метод возвращает для него `null`.

## Примеры

**Пример.** Код читает заголовок `X-Unit` текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$unit = Context::getCurrent()->getRequest()->getHeader('X-Unit');

echo $unit !== null ? htmlspecialcharsbx($unit) : 'No header';
```

Для запроса с заголовком `X-Unit: kg` код выведет `kg`. При запуске из консоли код выведет `No header`.

**Пример.** Код создает запрос с заголовками и читает их по разным именам:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['HTTP_X_UNIT' => 'kg', 'CONTENT_TYPE' => 'application/json']),
    [],
    [],
    [],
    []
);

var_dump($request->getHeader('x-unit'), $request->getHeader('Content-Type'), $request->getHeader('X_UNIT'));
```

Код выведет `string(2) "kg" string(16) "application/json" NULL`.

## Смотрите также

- [HttpRequest::getHeaders](get-headers.md)
- [HttpHeaders::get](../web/http-headers/get.md)
- [Request::isAjaxRequest](../request/is-ajax-request.md)
