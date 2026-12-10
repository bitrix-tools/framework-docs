---
title: Объединить маршруты в группу RoutingConfiguration::group
description: Метод RoutingConfiguration::group передает маршрутам группы префикс, имя, регулярные выражения и промежуточные обработчики из настроек конфигурации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutingConfiguration::group` объединяет маршруты в группу с общими настройками. Метод сразу вызывает функцию с конфигуратором, который получил настройки группы. Маршруты, которые функция объявляет, получают эти настройки. В файле маршрутов метод вызывают в конце цепочки настроек, например `$routes->prefix(...)->group(...)`.

Сигнатура метода в классе `Bitrix\Main\Routing\RoutingConfiguration`:

```php
public function group($callback)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию, которая объявляет маршруты группы. Функция получает конфигуратор [RoutingConfigurator](../routing-configurator/index.md) с настройками группы |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Задавайте настройки группы до вызова `group`.

## Особенности

Маршруты группы получают префикс, имя, регулярные выражения `where` и промежуточные обработчики `middleware`. Префикс и имя группы встают перед префиксом и именем маршрута, во вложенных группах — по порядку вложенности. Группа не передает маршрутам HTTP-методы, домен и значения по умолчанию `default`. Задайте их у каждого маршрута.

Во вложенной группе маршрут получает промежуточные обработчики внешней группы дважды. Для группы с обработчиком `m1` и вложенной группы с обработчиком `m2` список обработчиков маршрута — `['m1', 'm1', 'm2']`, и обработчик `m1` вызывается два раза.

Внутри группы с префиксом указывайте шаблон маршрута без начального `/`. Префикс `units` и шаблон `/list/` дают путь `/units//list/`.

Группа не создает маршрут. Метод [release](release.md) конфигурации группы возвращает пустой массив.

## Примеры

**Пример.** Код объявляет группу с префиксом, частью имени и регулярным выражением и строит URL маршрутов группы:

```php
<?php
use Bitrix\Main\Routing\Router;
use Bitrix\Main\Routing\RoutingConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$router = new Router();
$routes = new RoutingConfigurator();
$routes->setRouter($router);

$routes
    ->prefix('units')
    ->name('units.')
    ->where('code', '[a-z]+')
    ->group(static function (RoutingConfigurator $routes) {
        $routes->get('list/', static fn() => 'list')->name('list');
        $routes->get('{code}/', static fn(string $code) => $code)->name('detail');
    })
;

$router->releaseRoutes();

echo $router->route('units.list') . PHP_EOL;
echo $router->route('units.detail', ['code' => 'kg']);
```

Код выведет:

```text
/units/list/
/units/kg/
```

## Смотрите также

- [RoutingConfigurator::mergeOptionsWith](../routing-configurator/merge-options-with.md)
- [Options::mergeWith](../options/merge-with.md)
- [Роутинг](../../../../framework/routing.md#route-groups)
