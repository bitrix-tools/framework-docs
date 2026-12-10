---
title: Получить путь к файлу публичной страницы PublicPageController::getPath
description: Метод PublicPageController::getPath возвращает путь к файлу публичной страницы, который обработчик подключает по маршруту.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PublicPageController::getPath` возвращает путь к файлу страницы, который обработчик подключает по маршруту.

Сигнатура метода в классе `Bitrix\Main\Routing\Controllers\PublicPageController`:

```php
public function getPath()
```

## Возвращаемое значение

Метод возвращает путь в том виде, в котором его передали в [конструктор](construct.md).

## Примеры

**Пример.** Код выводит шаблоны маршрутов с обработчиком `PublicPageController` и пути к файлам страниц:

```php
<?php
use Bitrix\Main\Routing\Controllers\PublicPageController;
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes->any('/units/', new PublicPageController('/units/index.php'));
$routes->get('/units/list/', static fn() => 'list');

$router->releaseRoutes();

foreach ($router->getRoutes() as $route)
{
    $controller = $route->getController();
    if ($controller instanceof PublicPageController)
    {
        echo $route->getUri() . ' ' . $controller->getPath() . PHP_EOL;
    }
}
```

Код выведет `/units/ /units/index.php`.

## Смотрите также

- [PublicPageController::__construct](construct.md)
- [Route::getController](../../route/get-controller.md)
