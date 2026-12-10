---
title: Задать настройки конфигурации RoutingConfiguration::setOptions
description: Метод RoutingConfiguration::setOptions задает объект Options, в который конфигурация записывает настройки маршрута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::setOptions` задает объект настроек [Options](../options/index.md). В этот объект конфигурация записывает HTTP-методы и настройки `prefix`, `name`, `where` и другие. Метод [release](release.md) передает тот же объект маршруту. Метод [RoutingConfigurator::createConfiguration](../routing-configurator/create-configuration.md) вызывает `setOptions` сам и передает копию настроек конфигуратора.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function setOptions($options)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| options\* | `Bitrix\Main\Routing\Options` | Задает объект настроек |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Без объекта настроек методы `get`, `post`, `put`, `patch`, `options`, `delete`, `match` и методы настроек вызывают ошибку `Error`.

## Примеры

**Пример.** Код передает конфигурации настройки с именем маршрута и получает маршрут:

```php
<?php
use Bitrix\Main\Routing\Options;
use Bitrix\Main\Routing\RoutingConfiguration;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$options = new Options();
$options->name('units.list');

$configuration = new RoutingConfiguration();
$configuration->setOptions($options);
$configuration->get('/units/', static fn() => 'units');

$route = $configuration->release()[0];

echo $route->getOptions()->getFullName() . PHP_EOL;
echo implode(', ', $route->getOptions()->getMethods());
```

Код выведет:

```text
units.list
GET, HEAD
```

## Смотрите также

- [RoutingConfiguration::release](release.md)
- [Route::getOptions](../route/get-options.md)
