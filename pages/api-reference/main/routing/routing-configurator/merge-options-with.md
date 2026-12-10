---
title: Дополнить настройки конфигуратора RoutingConfigurator::mergeOptionsWith
description: Метод RoutingConfigurator::mergeOptionsWith добавляет к настройкам конфигуратора префикс, имя, регулярные выражения и промежуточные обработчики.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfigurator::mergeOptionsWith` дополняет настройки конфигуратора методом [Options::mergeWith](../options/merge-with.md). Все конфигурации, которые конфигуратор создаст после вызова, получают эти настройки. Метод [RoutingConfiguration::group](../routing-configuration/group.md) вызывает `mergeOptionsWith`, чтобы передать копии конфигуратора настройки группы.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfigurator`:

```php
public function mergeOptionsWith($anotherOptions)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| anotherOptions\* | `Bitrix\Main\Routing\Options` | Задает настройки, которые нужно добавить |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод добавляет префикс, имя, регулярные выражения `where` и промежуточные обработчики `middleware`. Префикс и имя встают перед собственными префиксом и именем маршрута. Метод не добавляет HTTP-методы, домен и значения по умолчанию `default`.

## Примеры

**Пример.** Код добавляет префикс и регулярное выражение ко всем следующим маршрутам конфигуратора:

```php
<?php
use Bitrix\Main\Routing\Options;
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$options = new Options();
$options->prefix('catalog');
$options->where('code', '[a-z]+');

$routes->mergeOptionsWith($options);
$routes->get('units/{code}/', static fn(string $code) => $code);

$router->releaseRoutes();
$route = $router->getRoutes()[0];

echo $route->getUri() . PHP_EOL;
var_export($route->getOptions()->getWhere());
```

Код выведет:

```text
/catalog/units/{code}/
array (
  'code' => '[a-z]+',
)
```

## Смотрите также

- [Options::mergeWith](../options/merge-with.md)
- [RoutingConfiguration::group](../routing-configuration/group.md)
