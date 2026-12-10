---
title: Создать конфигуратор маршрутов RoutingConfigurator::__construct
description: Конструктор RoutingConfigurator создает конфигуратор маршрутов с пустыми настройками.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `RoutingConfigurator::__construct` создает конфигуратор с пустыми настройками [Options](../options/index.md). Приложение передает в файл маршрутов готовый конфигуратор, поэтому конструктор нужен только для отдельного маршрутизатора.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfigurator`:

```php
public function __construct()
```

## Особенности

Перед объявлением маршрутов свяжите конфигуратор с маршрутизатором методом [setRouter](set-router.md). Без маршрутизатора методы `get`, `post`, `prefix` и другие вызывают ошибку `Error`.

## Примеры

**Пример.** Код создает конфигуратор для нового маршрутизатора и объявляет маршрут:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes->get('/units/', static fn() => 'units');

$router->releaseRoutes();
echo $router->getRoutes()[0]->getUri();
```

Код выведет `/units/`.

## Смотрите также

- [RoutingConfigurator::setRouter](set-router.md)
- [Router::releaseRoutes](../router/release-routes.md)
