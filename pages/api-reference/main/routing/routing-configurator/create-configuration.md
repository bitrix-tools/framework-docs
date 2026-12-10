---
title: Создать конфигурацию маршрута RoutingConfigurator::createConfiguration
description: Метод RoutingConfigurator::createConfiguration создает конфигурацию маршрута, передает ее маршрутизатору и возвращает для объявления маршрута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfigurator::createConfiguration` создает конфигурацию [RoutingConfiguration](../routing-configuration/index.md) и передает ее маршрутизатору методом [Router::registerConfiguration](../router/register-configuration.md). Конфигурация получает копию настроек конфигуратора, поэтому маршрут внутри группы наследует настройки группы.

Методы конфигуратора `get`, `post`, `prefix` и другие вызывают `createConfiguration` для каждого вызова. Вызовите метод напрямую, чтобы объявить маршрут методом [match](../routing-configuration/match.md). Конфигуратор не принимает метод `match` и выбрасывает `Bitrix\Main\SystemException`.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfigurator`:

```php
public function createConfiguration()
```

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Routing\RoutingConfiguration`.

## Особенности

Маршрут из конфигурации появится в маршрутизаторе после вызова [Router::releaseRoutes](../router/release-routes.md). Если в конфигурации нет маршрута, маршрутизатор не получает из нее маршрут.

Без маршрутизатора метод вызывает ошибку `Error`. Задайте маршрутизатор методом [setRouter](set-router.md).

## Примеры

**Пример.** Код объявляет маршрут для запросов `GET` и `POST` и строит URL по его имени:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes
    ->createConfiguration()
    ->match(['GET', 'POST'], '/units/form/', static fn() => 'form')
    ->name('units.form')
;

$router->releaseRoutes();
echo $router->route('units.form');
```

Код выведет `/units/form/`.

## Смотрите также

- [RoutingConfiguration::match](../routing-configuration/match.md)
- [Router::registerConfiguration](../router/register-configuration.md)
