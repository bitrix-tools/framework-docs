---
title: Построить адрес действия контроллера UrlManager::createByController
description: Метод UrlManager::createByController строит адрес действия по объекту контроллера модуля и короткому имени действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::createByController` строит адрес действия по объекту контроллера и короткому имени действия. Метод вычисляет полное имя действия из класса контроллера и передает его в [create](create.md).

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public function createByController(Controller $controller, $action, $params = array(), $absolute = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controller\* | [Bitrix\Main\Engine\Controller](../controller/index.md) | Задает контроллер |
| action\* | `string` | Задает имя действия без имени контроллера, например `deleteOption` |
| params | `array` | Задает параметры запроса. По умолчанию — пустой массив |
| absolute | `bool` | Значение `true` добавляет схему и хост. По умолчанию — `false` |

Типы `action`, `params` и `absolute` описывают назначение аргументов. Сигнатура PHP объявляет только тип `controller`.

## Возвращаемое значение

Метод возвращает объект [Uri](../../web/uri/index.md), как метод [create](create.md).

## Особенности

Метод строит имя действия так:

1. Разбирает имя класса контроллера на части. Составляет строку из производителя, двоеточия и остальных частей через точку. Производителя и модуль переводит в нижний регистр. Например, из `Bitrix\Main\Controller\UserOption` получается `bitrix:main.Controller.UserOption`.
2. Если файл класса назван не по правилам PSR-4, то есть начинается со строчной буквы, переводит все имя в нижний регистр. Метод контроллера [isLocatedUnderPsr4](../controller/is-located-under-psr4.md) проверяет, назван ли файл по правилам.
3. Для модулей Битрикс, то есть модулей без точки в идентификаторе, убирает префикс `bitrix:`. У модуля партнера, например `vendor.units`, префикс производителя остается.
4. Добавляет имя действия через точку.

Для класса `Bitrix\Main\Controller\UserOption` и действия `deleteOption` получится имя `main.controller.useroption.deleteOption`.

Для контроллера из файла `ajax.php` компонента вызывайте [createByComponentController](create-by-component-controller.md).

## Примеры

**Пример.** Код строит адрес действия `deleteOption` контроллера ядра `UserOption`:

```php
<?php
use Bitrix\Main\Controller\UserOption;
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = UrlManager::getInstance()->createByController(new UserOption(), 'deleteOption', ['category' => 'x', 'name' => 'y']);

echo $uri->getUri();
```

Код выведет `/bitrix/services/main/ajax.php?action=main.controller.useroption.deleteOption&SITE_ID=s1&category=x&name=y`. Значение `SITE_ID` зависит от сайта.

## Смотрите также

- [Controller::getActionUri](../controller/get-action-uri.md)
- [UrlManager::create](create.md)
