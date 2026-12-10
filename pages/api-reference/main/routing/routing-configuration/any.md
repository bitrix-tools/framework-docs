---
title: Объявить маршрут без ограничения HTTP-методов RoutingConfiguration::any
description: Метод RoutingConfiguration::any создает маршрут и не меняет список HTTP-методов в настройках конфигурации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::any` создает маршрут [Route](../route/index.md) из шаблона URL и обработчика. HTTP-методы в настройках конфигурации метод не меняет. Если список методов пуст, маршрутизатор принимает запрос с любым HTTP-методом. В файле маршрутов метод вызывают на конфигураторе, например `$routes->any(...)`.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function any($uri, $controller)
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

Если до или после `any` задать HTTP-методы через [methods](../options/methods.md), маршрут принимает только эти методы.

Конфигурация хранит один маршрут. Повторный вызов `any`, `get` или другого метода объявления на той же конфигурации заменяет маршрут.

## Примеры

**Пример.** Код объявляет маршрут без ограничения HTTP-методов и маршрут с методами `GET` и `POST`:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes->any('/units/', static fn() => 'units');
$routes->methods(['GET', 'POST'])->any('/units/form/', static fn() => 'form');

$router->releaseRoutes();

foreach ($router->getRoutes() as $route)
{
    echo $route->getUri() . ' ' . json_encode($route->getOptions()->getMethods()) . PHP_EOL;
}
```

Код выведет:

```text
/units/ []
/units/form/ ["GET","POST"]
```

## Смотрите также

- [RoutingConfiguration::match](match.md)
- [Options::methods](../options/methods.md)
- [Роутинг](../../../../framework/routing.md#http-methods)
