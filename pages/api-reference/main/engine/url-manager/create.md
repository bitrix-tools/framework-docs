---
title: Построить адрес действия UrlManager::create
description: Метод UrlManager::create строит адрес действия по полному имени на точке входа /bitrix/services/main/ajax.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::create` строит адрес действия по его полному имени, например `main.controller.useroption.deleteOption`. Остальные методы `create*` класса вычисляют имя действия и вызывают этот метод.

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public function create($action, $params = [], $absolute = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает полное имя действия — модуль, пространство имен контроллера и действие через точку |
| params | `array` | Задает параметры запроса. По умолчанию — пустой массив |
| absolute | `bool` | Значение `true` добавляет схему и хост из [getHostUrl](get-host-url.md). По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает объект [Uri](../../web/uri/index.md). Параметры адреса идут в таком порядке:

1. `action` — имя действия.
2. `SITE_ID` — идентификатор сайта. Метод добавляет его, если определена константа `SITE_ID` и запрос пришел не из административного раздела.
3. Параметры из `params`.

## Особенности

- Ключи `action` и `SITE_ID` в `params` заменяют значения, которые метод добавил сам.
- Адрес не содержит CSRF-токен. Для POST-запроса передайте `sessid` сами.

## Примеры

**Пример.** Код строит адрес действия `deleteOption` контроллера ядра `Bitrix\Main\Controller\UserOption`:

```php
<?php
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = UrlManager::getInstance()->create('main.controller.useroption.deleteOption', ['category' => 'x', 'name' => 'y']);

echo $uri->getUri();
```

Код выведет `/bitrix/services/main/ajax.php?action=main.controller.useroption.deleteOption&SITE_ID=s1&category=x&name=y`. Значение `SITE_ID` зависит от сайта.

## Смотрите также

- [UrlManager::createByController](create-by-controller.md)
- [UrlManager::getEndPoint](get-end-point.md)
- [Uri](../../web/uri/index.md)
