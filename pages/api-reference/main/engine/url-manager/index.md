---
title: UrlManager — адреса AJAX-действий
description: Класс Bitrix\Main\Engine\UrlManager строит адреса действий контроллеров и компонентов на точке входа /bitrix/services/main/ajax.php.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 20.5.462

{% endnote %}

## Когда использовать

Класс `UrlManager` строит адреса, по которым клиент вызывает действия [контроллеров](../controller/index.md) без `BX.ajax.runAction` — в ссылках, формах и в коде на сервере. Все адреса ведут на точку входа `/bitrix/services/main/ajax.php`, имя действия передается в параметре `action`.

Класс создает только один объект. Метод [getInstance](get-instance.md) возвращает его, конструктор закрыт. Методы возвращают объект [Uri](../../web/uri/index.md), к нему можно добавить параметры.

Метод контроллера [getActionUri](../controller/get-action-uri.md) вызывает [createByController](create-by-controller.md) или [createByComponentController](create-by-component-controller.md) в зависимости от каталога контроллера. Если объект контроллера уже есть, вызывайте `getActionUri`.

Подробнее — в статье [Контроллеры](../../../../framework/controllers.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInstance](get-instance.md) | Возвращает объект класса | |
| [create](create.md) | Строит адрес действия по полному имени | |
| [createByController](create-by-controller.md) | Строит адрес действия контроллера модуля | |
| [createByComponentController](create-by-component-controller.md) | Строит адрес действия контроллера из файла `ajax.php` компонента | |
| [createByBitrixComponent](create-by-bitrix-component.md) | Строит адрес действия компонента с интерфейсом `Controllerable` | |
| [getEndPoint](get-end-point.md) | Возвращает адрес точки входа для AJAX-запросов | |
| [getHostUrl](get-host-url.md) | Возвращает схему, хост и порт сайта | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `AJAX_END_POINT` | `'/bitrix/services/main/ajax.php'` | Путь точки входа для AJAX-запросов |
| `ABSOLUTE_URL` | `true` | Значение аргумента `absolute`, при котором методы строят адрес со схемой и хостом |

## Смотрите также

- [Controller](../controller/index.md)
- [Controller::getActionUri](../controller/get-action-uri.md)
- [Uri](../../web/uri/index.md)
- [Контроллеры](../../../../framework/controllers.md)
