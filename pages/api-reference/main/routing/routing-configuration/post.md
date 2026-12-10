---
title: Объявить маршрут для запросов POST RoutingConfiguration::post
description: Метод RoutingConfiguration::post создает маршрут, который обрабатывает запросы POST.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::post` создает маршрут для запросов `POST`. Метод записывает в настройки конфигурации HTTP-методы `['POST']` и создает маршрут [Route](../route/index.md) из шаблона URL и обработчика. В файле маршрутов метод вызывают на конфигураторе, например `$routes->post(...)`.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function post($uri, $controller)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri\* | `string` | Задает шаблон URL. Параметр шаблона указывайте в фигурных скобках, например `/units/{code}/`. Имя параметра — латинские буквы, цифры и `_` |
| controller\* | `mixed` | Задает обработчик маршрута, например замыкание, массив из имени класса контроллера и имени действия или объект [PublicPageController](../controllers/public-page-controller/index.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает текущий объект `RoutingConfiguration`. После вызова добавьте настройки маршрута, например [where](../options/where.md) или [name](../options/name.md).

## Особенности

Конфигурация хранит один маршрут. Повторный вызов `post`, `get` или другого метода объявления на той же конфигурации заменяет маршрут и HTTP-методы. Метод [any](any.md) заменяет только маршрут.

## Примеры

**Пример.** Код объявляет маршрут создания единицы измерения и выводит шаблон и HTTP-метод маршрута:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes
    ->post('/units/', static fn() => 'created')
;

$router->releaseRoutes();
$route = $router->getRoutes()[0];

echo $route->getUri() . PHP_EOL;
echo implode(', ', $route->getOptions()->getMethods());
```

Код выведет:

```text
/units/
POST
```

## Смотрите также

- [RoutingConfiguration::match](match.md)
- [RoutingConfiguration::any](any.md)
- [Роутинг](../../../../framework/routing.md#http-methods)
