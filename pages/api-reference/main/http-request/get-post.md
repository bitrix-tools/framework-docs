---
title: Получить параметр POST HttpRequest::getPost
description: Метод HttpRequest::getPost возвращает значение параметра POST или null, если параметра нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getPost` возвращает значение параметра POST, который PHP разобрал в массив `$_POST`. Параметры из строки запроса метод не читает.

Аналог в классическом API — элемент массива `$_POST`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getPost($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя параметра. Регистр букв учитывается |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку или массив, если имя поля задано с квадратными скобками, например `unit[]`. Если параметра нет, метод возвращает `null`.

## Особенности

Метод не читает тело в формате JSON, потому что PHP не разбирает его в `$_POST`. Данные JSON возвращает метод [getJsonList](get-json-list.md).

Если к запросу применили фильтр методом [addFilter](../request/add-filter.md), метод возвращает отфильтрованное значение. Исходное значение возвращает вызов `getPostList()->getRaw($name)`.

## Примеры

**Пример.** Код обрабатывает отправку формы с полем `unit`:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

if ($request->isPost() && check_bitrix_sessid())
{
    $unit = (string)$request->getPost('unit');
    echo 'Saved: ' . htmlspecialcharsbx($unit);
}
else
{
    echo 'Form is not sent';
}
```

Если форму с полями `unit=kg` и `sessid` отправили методом POST, код выведет `Saved: kg`. При запуске из консоли код выведет `Form is not sent`.

Функция `check_bitrix_sessid` сверяет параметр `sessid` запроса или заголовок `X-Bitrix-Csrf-Token` с идентификатором сессии. Поле `sessid` добавляет в форму функция `bitrix_sessid_post`.

**Пример.** Код создает запрос с полем формы и читает его:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    ['unit' => 'kg', 'status' => ['new', 'done']],
    [],
    []
);

var_dump($request->getPost('unit'), $request->getPost('status')[1], $request->getPost('sort'));
```

Код выведет `string(2) "kg" string(4) "done" NULL`.

## Смотрите также

- [HttpRequest::getPostList](get-post-list.md)
- [HttpRequest::isPost](is-post.md)
- [HttpRequest::getQuery](get-query.md)
- [Запрос и ответ](../../../framework/request-response.md)
