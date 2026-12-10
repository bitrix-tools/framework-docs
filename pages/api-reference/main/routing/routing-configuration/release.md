---
title: Получить маршрут конфигурации RoutingConfiguration::release
description: Метод RoutingConfiguration::release передает маршруту настройки конфигурации и возвращает маршрут в массиве.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::release` передает маршруту настройки конфигурации и возвращает маршрут. Метод [Router::releaseRoutes](../router/release-routes.md) вызывает `release` для каждой конфигурации и собирает маршруты в список маршрутизатора.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function release()
```

## Возвращаемое значение

Метод возвращает массив с одним объектом [Route](../route/index.md), если в конфигурации объявлен маршрут. Если конфигурация описывает группу или маршрута в ней нет, метод возвращает пустой массив.

Маршрут получает тот же объект настроек, что и конфигурация.

## Примеры

**Пример.** Код получает маршруты из конфигурации маршрута и из конфигурации группы:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$routes = new RoutingConfigurator();
$routes->setRouter(new Router());

$single = $routes->get('/units/', static fn() => 'units');

$group = $routes->prefix('units');
$group->group(static function (RoutingConfigurator $routes) {
    $routes->get('list/', static fn() => 'list');
});

echo count($single->release()) . PHP_EOL;
echo count($group->release());
```

Код выведет `1` и `0`.

## Смотрите также

- [Router::releaseRoutes](../router/release-routes.md)
- [RoutingConfiguration::setOptions](set-options.md)
