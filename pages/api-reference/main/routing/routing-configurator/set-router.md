---
title: Связать конфигуратор с маршрутизатором RoutingConfigurator::setRouter
description: Метод RoutingConfigurator::setRouter задает маршрутизатор, которому конфигуратор передает конфигурации маршрутов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfigurator::setRouter` задает маршрутизатор [Router](../router/index.md), которому конфигуратор передает конфигурации маршрутов. Для конфигуратора, который получают файлы маршрутов, метод вызывает приложение. Вызывайте метод, если создаете конфигуратор конструктором.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfigurator`:

```php
public function setRouter($router)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| router\* | `Bitrix\Main\Routing\Router` | Задает маршрутизатор |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код вызывает функцию, как в файле маршрутов, с конфигуратором отдельного маршрутизатора и выводит имена и HTTP-методы маршрутов:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$callback = static function (RoutingConfigurator $routes) {
    $routes->get('/units/', static fn() => 'units')->name('units.list');
    $routes->post('/units/', static fn() => 'created')->name('units.add');
};

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$callback($routes);
$router->releaseRoutes();

foreach ($router->getRoutes() as $route)
{
    echo $route->getOptions()->getFullName() . ' ' . implode(', ', $route->getOptions()->getMethods()) . PHP_EOL;
}
```

Код выведет:

```text
units.list GET, HEAD
units.add POST
```

## Смотрите также

- [RoutingConfigurator::getRouter](get-router.md)
- [Router::releaseRoutes](../router/release-routes.md)
