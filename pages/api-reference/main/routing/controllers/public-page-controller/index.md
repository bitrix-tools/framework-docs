---
title: PublicPageController — обработчик маршрута для файла публичной страницы
description: Класс Bitrix\Main\Routing\Controllers\PublicPageController подключает по маршруту файл публичной страницы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Routing\Controllers`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `PublicPageController` подключает по маршруту файл публичной страницы. В файле маршрутов объект передают как обработчик в методы `any`, `get` и другие методы объявления маршрута [RoutingConfiguration](../../routing-configuration/index.md).

Класс нужен при миграции с `urlrewrite.php`. Страница остается файлом, а адрес задает маршрут. Для новых страниц используйте контроллеры.

Страница получает значения параметров маршрута из `$_GET` и `$_REQUEST`. После подключения файла страницы выполнение скрипта завершается.

Подробнее — в разделе [Миграция с устаревшего urlrewrite.php](../../../../../framework/routing.md#urlrewrite-migration) статьи «Роутинг».

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает обработчик для файла публичной страницы | |
| [getPath](get-path.md) | Возвращает путь к файлу публичной страницы | |

## Смотрите также

- [RoutingConfiguration::any](../../routing-configuration/any.md)
- [Route::getController](../../route/get-controller.md)
- [Роутинг](../../../../../framework/routing.md#route-handlers)
