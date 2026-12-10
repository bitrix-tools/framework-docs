---
title: Связать конфигурацию с конфигуратором RoutingConfiguration::setConfigurator
description: Метод RoutingConfiguration::setConfigurator задает конфигуратор, который метод group копирует для маршрутов группы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::setConfigurator` задает конфигуратор [RoutingConfigurator](../routing-configurator/index.md). Метод [group](group.md) копирует конфигуратор для маршрутов группы. Метод [RoutingConfigurator::createConfiguration](../routing-configurator/create-configuration.md) вызывает `setConfigurator` сам.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function setConfigurator($configurator)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| configurator\* | `Bitrix\Main\Routing\RoutingConfigurator` | Задает конфигуратор |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Без конфигуратора метод `group` вызывает ошибку `Error`.

## Примеры

**Пример.** Код создает конфигурацию конструктором, задает конфигуратор и настройки и объявляет группу:

```php
<?php
use Bitrix\Main\Routing\Options;
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfiguration;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$configuration = new RoutingConfiguration();
$configuration->setConfigurator($routes);
$configuration->setOptions(new Options());

$configuration
    ->prefix('units')
    ->group(static function (RoutingConfigurator $routes) {
        $routes->get('list/', static fn() => 'list');
    })
;

$router->releaseRoutes();
echo $router->getRoutes()[0]->getUri();
```

Код выведет `/units/list/`.

## Смотрите также

- [RoutingConfiguration::group](group.md)
- [RoutingConfigurator::createConfiguration](../routing-configurator/create-configuration.md)
