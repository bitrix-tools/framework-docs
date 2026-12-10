---
title: RoutingConfigurator — конфигуратор маршрутов
description: Класс Bitrix\Main\Routing\RoutingConfigurator объявляет маршруты в файле маршрутов и передает их маршрутизатору Router.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Routing`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RoutingConfigurator` объявляет маршруты. Файл маршрутов возвращает функцию, которая принимает объект `RoutingConfigurator`. Приложение создает объект, связывает его с маршрутизатором [Router](../router/index.md) и вызывает функцию из каждого файла маршрутов.

Методы `get`, `post`, `any` и другие объявляют маршрут, методы `prefix`, `name`, `where` и другие задают настройки. Каждый такой вызов создает новую конфигурацию [RoutingConfiguration](../routing-configuration/index.md) и возвращает ее для цепочки вызовов. Метод `group` ничего не возвращает.

Создавайте объект конструктором, только если маршруты нужны в отдельном маршрутизаторе, например чтобы проверить файл маршрутов в тесте.

Подробнее о маршрутах — в статье [Роутинг](../../../../framework/routing.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает конфигуратор с пустыми настройками | |
| [createConfiguration](create-configuration.md) | Создает конфигурацию маршрута и передает ее маршрутизатору | |
| [mergeOptionsWith](merge-options-with.md) | Дополняет настройки конфигуратора | |
| [getRouter](get-router.md) | Возвращает маршрутизатор конфигуратора | |
| [setRouter](set-router.md) | Связывает конфигуратор с маршрутизатором | |

## Методы объявления маршрутов и настроек

Конфигуратор передает вызовы методов из таблицы новой конфигурации `RoutingConfiguration`. Описание каждого метода — на странице класса, который его выполняет.

| Метод | Описание |
| --- | --- |
| [get](../routing-configuration/get.md) | Объявляет маршрут для запросов `GET` и `HEAD` |
| [post](../routing-configuration/post.md) | Объявляет маршрут для запросов `POST` |
| [put](../routing-configuration/put.md) | Объявляет маршрут для запросов `PUT` |
| [patch](../routing-configuration/patch.md) | Объявляет маршрут для запросов `PATCH` |
| [options](../routing-configuration/options.md) | Объявляет маршрут для запросов `OPTIONS` |
| [delete](../routing-configuration/delete.md) | Объявляет маршрут для запросов `DELETE` |
| [any](../routing-configuration/any.md) | Объявляет маршрут без ограничения HTTP-методов |
| [group](../routing-configuration/group.md) | Объединяет маршруты в группу с общими настройками |
| [methods](../options/methods.md) | Задает HTTP-методы маршрута |
| [prefix](../options/prefix.md) | Задает префикс пути |
| [name](../options/name.md) | Задает имя маршрута или часть имени группы |
| [where](../options/where.md) | Задает регулярное выражение параметра |
| [default](../options/default.md) | Задает значение параметра по умолчанию |
| [middleware](../options/middleware.md) | Добавляет промежуточный обработчик |
| [domain](../options/domain.md) | Задает домен |

Конфигуратор не принимает методы `head` и `match`. Для них и для любого имени не из таблицы конфигуратор выбрасывает `Bitrix\Main\SystemException`. Чтобы объявить маршрут для нескольких HTTP-методов, вызовите [RoutingConfiguration::match](../routing-configuration/match.md) на конфигурации, например после [createConfiguration](create-configuration.md).

## Смотрите также

- [RoutingConfiguration](../routing-configuration/index.md)
- [Router](../router/index.md)
- [Options](../options/index.md)
- [Роутинг](../../../../framework/routing.md)
