---
title: RoutingConfiguration — конфигурация маршрута
description: Класс Bitrix\Main\Routing\RoutingConfiguration хранит один маршрут или группу маршрутов вместе с их настройками.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Routing`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RoutingConfiguration` хранит один маршрут или группу маршрутов вместе с настройками [Options](../options/index.md). Методы конфигуратора [RoutingConfigurator](../routing-configurator/index.md) — `get`, `post`, `prefix`, `name` и другие — возвращают конфигурацию. Методы конфигурации продолжают цепочку вызовов в файле маршрутов.

Методы `get`, `post`, `put`, `patch`, `options`, `delete`, `any` и `match` объявляют маршрут. Метод [group](group.md) объединяет маршруты с общими настройками.

Методы `methods`, `middleware`, `prefix`, `name`, `domain`, `where` и `default` задают настройки маршрута. Конфигурация передает их объекту `Options` и возвращает себя. Описание каждой настройки — на странице класса [Options](../options/index.md). Для других имен конфигурация выбрасывает `Bitrix\Main\SystemException`.

Конфигурацию создает метод [RoutingConfigurator::createConfiguration](../routing-configurator/create-configuration.md), конструктор вызывать не нужно. Методы [setConfigurator](set-configurator.md), [setOptions](set-options.md) и [release](release.md) вызывают конфигуратор и маршрутизатор [Router](../router/index.md). В файле маршрутов эти методы не нужны.

Подробнее о маршрутах — в статье [Роутинг](../../../../framework/routing.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [get](get.md) | Объявляет маршрут для запросов `GET` и `HEAD` | |
| [post](post.md) | Объявляет маршрут для запросов `POST` | |
| [put](put.md) | Объявляет маршрут для запросов `PUT` | |
| [patch](patch.md) | Объявляет маршрут для запросов `PATCH` | |
| [options](options.md) | Объявляет маршрут для запросов `OPTIONS` | |
| [delete](delete.md) | Объявляет маршрут для запросов `DELETE` | |
| [any](any.md) | Объявляет маршрут без ограничения HTTP-методов | |
| [match](match.md) | Объявляет маршрут для нескольких HTTP-методов | |
| [group](group.md) | Объединяет маршруты в группу с общими настройками | |
| [setConfigurator](set-configurator.md) | Связывает конфигурацию с конфигуратором | |
| [setOptions](set-options.md) | Задает объект настроек конфигурации | |
| [release](release.md) | Передает маршруту настройки и возвращает массив с маршрутом | |

## Смотрите также

- [RoutingConfigurator](../routing-configurator/index.md)
- [Options](../options/index.md)
- [Route](../route/index.md)
- [Роутинг](../../../../framework/routing.md)
