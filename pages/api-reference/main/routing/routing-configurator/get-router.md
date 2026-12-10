---
title: Получить маршрутизатор RoutingConfigurator::getRouter
description: Метод RoutingConfigurator::getRouter возвращает маршрутизатор, которому конфигуратор передает конфигурации маршрутов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfigurator::getRouter` возвращает маршрутизатор [Router](../router/index.md), которому конфигуратор передает конфигурации маршрутов.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfigurator`:

```php
public function getRouter()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Routing\Router`, заданный методом [setRouter](set-router.md). Если маршрутизатор не задан, метод возвращает `null`.

## Примеры

**Пример.** Код получает маршрутизатор до и после вызова `setRouter`:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$routes = new RoutingConfigurator();
var_export($routes->getRouter());
echo PHP_EOL;

$routes->setRouter(new Router());
echo get_class($routes->getRouter());
```

Код выведет:

```text
NULL
Bitrix\Main\Routing\Router
```

## Смотрите также

- [RoutingConfigurator::setRouter](set-router.md)
