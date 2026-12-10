---
title: Объявить маршрут для нескольких HTTP-методов RoutingConfiguration::match
description: Метод RoutingConfiguration::match создает маршрут, который обрабатывает запросы с перечисленными HTTP-методами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::match` создает маршрут для запросов с перечисленными HTTP-методами. Метод записывает список методов в настройки конфигурации и создает маршрут [Route](../route/index.md) из шаблона URL и обработчика.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function match($methods, $uri, $controller)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| methods\* | `array` | Задает HTTP-методы маршрута, например `['GET', 'POST']`. Маршрутизатор сравнивает метод запроса с элементами списка с учетом регистра, поэтому указывайте методы заглавными буквами |
| uri\* | `string` | Задает шаблон URL. Параметр шаблона указывайте в фигурных скобках, например `/units/{code}/`. Имя параметра — латинские буквы, цифры и `_` |
| controller\* | `mixed` | Задает обработчик маршрута, например замыкание, массив из имени класса контроллера и имени действия или объект [PublicPageController](../controllers/public-page-controller/index.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает текущий объект `RoutingConfiguration`. После вызова добавьте настройки маршрута, например [where](../options/where.md) или [name](../options/name.md).

## Особенности

Конфигуратор `RoutingConfigurator` не принимает метод `match`, поэтому вызов `$routes->match(...)` выбрасывает `Bitrix\Main\SystemException`. Вызовите метод на конфигурации — после метода настройки, например `name`, или после [RoutingConfigurator::createConfiguration](../routing-configurator/create-configuration.md).

Конфигурация хранит один маршрут. Повторный вызов `match`, `get` или другого метода объявления на той же конфигурации заменяет маршрут и HTTP-методы. Метод [any](any.md) заменяет только маршрут.

## Примеры

**Пример.** Код объявляет именованный маршрут формы для запросов `GET` и `POST`:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes
    ->name('units.form')
    ->match(['GET', 'POST'], '/units/form/', static fn() => 'form')
;

$router->releaseRoutes();
$route = $router->getRoutes()[0];

echo $route->getOptions()->getFullName() . PHP_EOL;
echo implode(', ', $route->getOptions()->getMethods());
```

Код выведет:

```text
units.form
GET, POST
```

## Смотрите также

- [RoutingConfiguration::any](any.md)
- [RoutingConfigurator::createConfiguration](../routing-configurator/create-configuration.md)
- [Роутинг](../../../../framework/routing.md#http-methods)
