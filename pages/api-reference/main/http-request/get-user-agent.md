---
title: Получить заголовок User-Agent HttpRequest::getUserAgent
description: Метод HttpRequest::getUserAgent возвращает значение заголовка User-Agent из переменной сервера HTTP_USER_AGENT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getUserAgent` возвращает значение заголовка `User-Agent` — строку, которой браузер или другой клиент описывает себя. Метод читает переменную сервера `HTTP_USER_AGENT`.

Аналог в классическом API — элемент массива `$_SERVER['HTTP_USER_AGENT']`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getUserAgent()
```

## Возвращаемое значение

Метод возвращает строку заголовка как есть. Если заголовка нет, например при запуске из консоли, метод возвращает `null`.

Значение задает клиент. Перед выводом в HTML экранируйте его.

## Примеры

**Пример.** Код выводит заголовок `User-Agent` текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userAgent = Context::getCurrent()->getRequest()->getUserAgent();

echo $userAgent !== null ? htmlspecialcharsbx($userAgent) : 'No User-Agent';
```

Для запроса утилитой curl код выведет строку вида `curl/8.22.0`. При запуске из консоли код выведет `No User-Agent`.

## Смотрите также

- [HttpRequest::getHeader](get-header.md)
- [HttpRequest::getRemoteAddress](get-remote-address.md)
