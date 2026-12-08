---
title: Проверить, что запрос отправлен методом POST HttpRequest::isPost
description: Метод HttpRequest::isPost возвращает true, если HTTP-метод запроса — POST.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::isPost` проверяет, что запрос отправлен HTTP-методом `POST`. Метод сравнивает результат [getRequestMethod](get-request-method.md) со строкой `POST`.

Аналог в классическом API — проверка `$_SERVER['REQUEST_METHOD'] == 'POST'`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function isPost()
```

## Возвращаемое значение

Метод возвращает `true`, если HTTP-метод запроса — `POST`. Для других методов и при запуске из консоли метод возвращает `false`.

## Особенности

Метод сравнивает строки с учетом регистра, поэтому для значения `post` вернет `false`.

Метод проверяет только HTTP-метод, а не данные. Запрос `POST` с телом в формате JSON дает `true`, но метод [getPostList](get-post-list.md) у такого запроса возвращает пустой словарь. Данные JSON возвращает метод [getJsonList](get-json-list.md).

## Примеры

**Пример.** Код сохраняет данные формы, только если форму отправили методом POST и она прошла проверку идентификатора сессии:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

if (!$request->isPost())
{
    echo 'Show form';
}
elseif (!check_bitrix_sessid())
{
    echo 'Session expired';
}
else
{
    echo 'Save: ' . htmlspecialcharsbx((string)$request->getPost('unit'));
}
```

Для запроса методом GET код выведет `Show form`. Если форму с полями `unit=kg` и `sessid` отправили методом POST, код выведет `Save: kg`. При запуске из консоли код выведет `Show form`.

**Пример.** Код создает запросы с разными методами и проверяет их:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['POST', 'GET', 'post'] as $method)
{
    $request = new HttpRequest(new Server(['REQUEST_METHOD' => $method]), [], [], [], []);
    echo $method . ': ' . ($request->isPost() ? 'yes' : 'no') . ' ';
}
```

Код выведет `POST: yes GET: no post: no`.

## Смотрите также

- [HttpRequest::getRequestMethod](get-request-method.md)
- [HttpRequest::getPost](get-post.md)
