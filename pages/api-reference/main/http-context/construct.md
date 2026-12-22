---
title: Создать контекст HTTP-запроса HttpContext::__construct
description: Конструктор HttpContext создает пустой контекст для объекта HttpApplication. Запрос, ответ и сервер задает метод initialize.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `HttpContext::__construct` создает контекст и сохраняет в нем приложение. Конструктор не задает запрос, ответ и сервер — их задает метод [Context::initialize](../context/initialize.md).

Ядро само создает контекст текущего запроса в методе `HttpApplication::initializeContext`. Конструктор нужен, чтобы собрать отдельный контекст, например для теста.

Сигнатура метода в классе `Bitrix\Main\HttpContext`:

```php
public function __construct(HttpApplication $application)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| application\* | [Bitrix\Main\HttpApplication](../http-application/index.md) | Задает приложение. Метод [Context::getApplication](../context/get-application.md) возвращает этот объект |

## Особенности

- Конструктор базового класса [Context](../context/index.md) принимает любой `Application`, а конструктор `HttpContext` — только `HttpApplication`.
- Новый контекст не становится текущим. Метод [Context::getCurrent](../context/get-current.md) по-прежнему возвращает контекст приложения.
- До вызова `initialize` методы `getRequest`, `getResponse` и `getServer` возвращают `null`, а методы [rewriteUri](rewrite-uri.md) и [transferUri](transfer-uri.md) завершаются ошибкой.

## Примеры

**Пример.** Код собирает отдельный контекст с подставными данными сервера и выводит запрос до вызова `initialize` и хост запроса после него. Код не меняет контекст текущего запроса:

```php
<?php
use Bitrix\Main\HttpApplication;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new HttpContext(HttpApplication::getInstance());

var_dump($context->getRequest());

$server = new Server(['HTTP_HOST' => 'example.ru']);
$request = new HttpRequest($server, [], [], [], []);
$context->initialize($request, new HttpResponse(), $server);

echo $context->getRequest()->getHttpHost();
```

Код выведет:

```text
NULL
example.ru
```

## Смотрите также

- [Context::initialize](../context/initialize.md)
- [HttpApplication](../http-application/index.md)
